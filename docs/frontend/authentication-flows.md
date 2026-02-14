# DocVerse-AI Authentication & Authorization Flows

## Table of Contents
1. [Authentication Architecture](#authentication-architecture)
2. [Login Flow](#login-flow)
3. [Registration Flow](#registration-flow)
4. [Password Reset Flow](#password-reset-flow)
5. [Session Management](#session-management)
6. [Authorization Components](#authorization-components)
7. [Permission-Based UI](#permission-based-ui)
8. [Security Best Practices](#security-best-practices)

---

## Authentication Architecture

### Authentication State Management

```typescript
// store/slices/authSlice.ts
interface AuthState {
  isAuthenticated: boolean;
  user: User | null;
  token: string | null;
  refreshToken: string | null;
  permissions: string[];
  roles: string[];
  isLoading: boolean;
  error: string | null;
  lastActivity: number;
}

interface User {
  id: string;
  email: string;
  username: string;
  firstName: string;
  lastName: string;
  avatar?: string;
  tenantId: string;
  roles: string[];
  permissions: string[];
  preferences: UserPreferences;
}

interface UserPreferences {
  theme: 'light' | 'dark' | 'system';
  language: string;
  timezone: string;
  notifications: NotificationPreferences;
}
```

### JWT Token Management

```typescript
// services/tokenService.ts
class TokenService {
  private readonly ACCESS_TOKEN_KEY = 'docverse_access_token';
  private readonly REFRESH_TOKEN_KEY = 'docverse_refresh_token';
  private readonly TOKEN_REFRESH_THRESHOLD = 5 * 60 * 1000; // 5 minutes

  getAccessToken(): string | null {
    return localStorage.getItem(this.ACCESS_TOKEN_KEY);
  }

  getRefreshToken(): string | null {
    return localStorage.getItem(this.REFRESH_TOKEN_KEY);
  }

  setTokens(accessToken: string, refreshToken: string): void {
    localStorage.setItem(this.ACCESS_TOKEN_KEY, accessToken);
    localStorage.setItem(this.REFRESH_TOKEN_KEY, refreshToken);
  }

  clearTokens(): void {
    localStorage.removeItem(this.ACCESS_TOKEN_KEY);
    localStorage.removeItem(this.REFRESH_TOKEN_KEY);
  }

  isTokenExpiringSoon(token: string): boolean {
    try {
      const decoded = jwtDecode<JwtPayload>(token);
      const expirationTime = decoded.exp! * 1000;
      const currentTime = Date.now();
      return expirationTime - currentTime < this.TOKEN_REFRESH_THRESHOLD;
    } catch {
      return true;
    }
  }

  parseToken(token: string): JwtPayload | null {
    try {
      return jwtDecode<JwtPayload>(token);
    } catch {
      return null;
    }
  }
}

export const tokenService = new TokenService();
```

---

## Login Flow

### Login Component

```typescript
// components/pages/LoginPage.tsx
interface LoginPageProps {}

const LoginPage: React.FC<LoginPageProps> = () => {
  const { t } = useTranslation();
  const navigate = useNavigate();
  const { login, isLoading, error } = useAuth();
  
  const {
    register,
    handleSubmit,
    formState: { errors },
    setError: setFormError,
  } = useForm<LoginFormData>({
    resolver: zodResolver(loginSchema),
  });

  const onSubmit = async (data: LoginFormData) => {
    try {
      await login(data);
      navigate('/dashboard');
    } catch (err) {
      if (err instanceof ApiError) {
        setFormError('root', { message: err.message });
      }
    }
  };

  return (
    <AuthLayout title={t('auth.login.title')}>
      <form onSubmit={handleSubmit(onSubmit)} className="login-form">
        <FormField
          label={t('auth.email')}
          error={errors.email?.message}
        >
          <Input
            type="email"
            {...register('email')}
            placeholder={t('auth.emailPlaceholder')}
            autoComplete="email"
          />
        </FormField>

        <FormField
          label={t('auth.password')}
          error={errors.password?.message}
        >
          <Input
            type="password"
            {...register('password')}
            placeholder={t('auth.passwordPlaceholder')}
            autoComplete="current-password"
          />
        </FormField>

        <div className="login-form__options">
          <Checkbox {...register('rememberMe')}>
            {t('auth.rememberMe')}
          </Checkbox>
          <Link to="/auth/forgot-password" className="forgot-password">
            {t('auth.forgotPassword')}
          </Link>
        </div>

        {error && (
          <Alert variant="error" className="login-error">
            {error}
          </Alert>
        )}

        <Button
          type="submit"
          variant="primary"
          fullWidth
          disabled={isLoading}
          className="login-button"
        >
          {isLoading ? <Spinner size="sm" /> : t('auth.login')}
        </Button>

        <div className="login-form__divider">
          <span>{t('auth.or')}</span>
        </div>

        <div className="social-login">
          <SocialLoginButton provider="google" />
          <SocialLoginButton provider="github" />
          <SocialLoginButton provider="microsoft" />
        </div>

        <div className="login-form__footer">
          <span>{t('auth.noAccount')}</span>
          <Link to="/auth/register">{t('auth.register')}</Link>
        </div>
      </form>
    </AuthLayout>
  );
};
```

### Login Hook

```typescript
// hooks/useAuth.ts
export const useAuth = () => {
  const dispatch = useAppDispatch();
  const authState = useAppSelector((state) => state.auth);

  const login = useCallback(
    async (credentials: LoginCredentials): Promise<void> => {
      try {
        dispatch(authSlice.actions.setLoading(true));
        dispatch(authSlice.actions.setError(null));

        const response = await authApi.endpoints.login.initiate(credentials);
        const { user, accessToken, refreshToken } = response.data;

        // Store tokens
        tokenService.setTokens(accessToken, refreshToken);

        // Update auth state
        dispatch(
          authSlice.actions.setAuth({
            user,
            token: accessToken,
            permissions: user.permissions,
            roles: user.roles,
          })
        );

        // Initialize user preferences
        await dispatch(userApi.endpoints.getPreferences.initiate());

        // Track login event
        analytics.track('user_logged_in', {
          userId: user.id,
          method: 'email',
        });
      } catch (error) {
        dispatch(authSlice.actions.setError(error.message));
        throw error;
      } finally {
        dispatch(authSlice.actions.setLoading(false));
      }
    },
    [dispatch]
  );

  const logout = useCallback(async (): Promise<void> => {
    try {
      // Call logout endpoint
      await authApi.endpoints.logout.initiate();
    } catch (error) {
      // Continue with logout even if API call fails
      console.error('Logout API call failed:', error);
    }

    // Clear local state
    tokenService.clearTokens();
    dispatch(authSlice.actions.clearAuth());

    // Track logout event
    analytics.track('user_logged_out');

    // Redirect to login page
    window.location.href = '/auth/login';
  }, [dispatch]);

  const refreshToken = useCallback(async (): Promise<void> => {
    const refreshToken = tokenService.getRefreshToken();
    if (!refreshToken) {
      throw new Error('No refresh token available');
    }

    try {
      const response = await authApi.endpoints.refreshToken.initiate({
        refreshToken,
      });

      const { accessToken: newAccessToken } = response.data;
      tokenService.setTokens(newAccessToken, refreshToken);

      dispatch(
        authSlice.actions.updateToken({
          token: newAccessToken,
        })
      );
    } catch (error) {
      // Refresh failed, force logout
      await logout();
      throw error;
    }
  }, [dispatch, logout]);

  return {
    ...authState,
    login,
    logout,
    refreshToken,
  };
};
```

---

## Registration Flow

### Registration Component

```typescript
// components/pages/RegisterPage.tsx
const RegisterPage: React.FC = () => {
  const { t } = useTranslation();
  const navigate = useNavigate();
  const { register: registerUser, isLoading, error } = useAuth();

  const {
    register,
    handleSubmit,
    formState: { errors },
    setError,
    watch,
  } = useForm<RegisterFormData>({
    resolver: zodResolver(registerSchema),
  });

  const password = watch('password');

  const onSubmit = async (data: RegisterFormData) => {
    try {
      await registerUser(data);
      navigate('/auth/verify-email', { 
        state: { email: data.email } 
      });
    } catch (err) {
      if (err instanceof ApiError) {
        setError('root', { message: err.message });
      }
    }
  };

  return (
    <AuthLayout title={t('auth.register.title')}>
      <form onSubmit={handleSubmit(onSubmit)} className="register-form">
        <div className="register-form__name-fields">
          <FormField
            label={t('auth.firstName')}
            error={errors.firstName?.message}
            className="name-field"
          >
            <Input
              {...register('firstName')}
              placeholder={t('auth.firstNamePlaceholder')}
              autoComplete="given-name"
            />
          </FormField>

          <FormField
            label={t('auth.lastName')}
            error={errors.lastName?.message}
            className="name-field"
          >
            <Input
              {...register('lastName')}
              placeholder={t('auth.lastNamePlaceholder')}
              autoComplete="family-name"
            />
          </FormField>
        </div>

        <FormField
          label={t('auth.email')}
          error={errors.email?.message}
        >
          <Input
            type="email"
            {...register('email')}
            placeholder={t('auth.emailPlaceholder')}
            autoComplete="email"
          />
        </FormField>

        <FormField
          label={t('auth.username')}
          error={errors.username?.message}
        >
          <Input
            {...register('username')}
            placeholder={t('auth.usernamePlaceholder')}
            autoComplete="username"
          />
        </FormField>

        <FormField
          label={t('auth.password')}
          error={errors.password?.message}
        >
          <PasswordInput
            {...register('password')}
            placeholder={t('auth.passwordPlaceholder')}
            autoComplete="new-password"
            strengthIndicator
          />
        </FormField>

        <FormField
          label={t('auth.confirmPassword')}
          error={errors.confirmPassword?.message}
        >
          <PasswordInput
            {...register('confirmPassword')}
            placeholder={t('auth.confirmPasswordPlaceholder')}
            autoComplete="new-password"
          />
        </FormField>

        <FormField
          label={t('auth.tenantName')}
          error={errors.tenantName?.message}
        >
          <Input
            {...register('tenantName')}
            placeholder={t('auth.tenantNamePlaceholder')}
          />
        </FormField>

        <div className="register-form__terms">
          <Checkbox {...register('acceptTerms')}>
            <span>
              {t('auth.acceptTerms')}{' '}
              <Link to="/terms" target="_blank">
                {t('auth.termsOfService')}
              </Link>{' '}
              {t('auth.and')}{' '}
              <Link to="/privacy" target="_blank">
                {t('auth.privacyPolicy')}
              </Link>
            </span>
          </Checkbox>
        </div>

        {error && (
          <Alert variant="error" className="register-error">
            {error}
          </Alert>
        )}

        <Button
          type="submit"
          variant="primary"
          fullWidth
          disabled={isLoading}
          className="register-button"
        >
          {isLoading ? <Spinner size="sm" /> : t('auth.createAccount')}
        </Button>

        <div className="register-form__footer">
          <span>{t('auth.hasAccount')}</span>
          <Link to="/auth/login">{t('auth.signIn')}</Link>
        </div>
      </form>
    </AuthLayout>
  );
};
```

### Email Verification

```typescript
// components/pages/EmailVerificationPage.tsx
const EmailVerificationPage: React.FC = () => {
  const { t } = useTranslation();
  const location = useLocation();
  const navigate = useNavigate();
  const { verifyEmail, resendVerification } = useAuth();
  
  const [isVerified, setIsVerified] = useState(false);
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  const email = location.state?.email || '';

  useEffect(() => {
    if (!email) {
      navigate('/auth/register');
    }
  }, [email, navigate]);

  const handleResend = async () => {
    try {
      setIsLoading(true);
      setError(null);
      await resendVerification(email);
    } catch (err) {
      setError(err.message);
    } finally {
      setIsLoading(false);
    }
  };

  return (
    <AuthLayout title={t('auth.verifyEmail.title')}>
      <div className="email-verification">
        <div className="verification-icon">
          <Icon name="mail" size="xl" />
        </div>
        
        <h2>{t('auth.verifyEmail.heading')}</h2>
        
        <p className="verification-message">
          {t('auth.verifyEmail.message', { email })}
        </p>

        {isVerified ? (
          <div className="verification-success">
            <Icon name="check-circle" color="success" />
            <p>{t('auth.verifyEmail.success')}</p>
            <Button onClick={() => navigate('/auth/login')}>
              {t('auth.signIn')}
            </Button>
          </div>
        ) : (
          <div className="verification-actions">
            <Button
              variant="primary"
              onClick={handleResend}
              disabled={isLoading}
              className="resend-button"
            >
              {isLoading ? <Spinner size="sm" /> : t('auth.verifyEmail.resend')}
            </Button>
            
            <Button
              variant="ghost"
              onClick={() => navigate('/auth/login')}
              className="back-button"
            >
              {t('auth.verifyEmail.backToLogin')}
            </Button>
          </div>
        )}

        {error && (
          <Alert variant="error" className="verification-error">
            {error}
          </Alert>
        )}

        <div className="verification-help">
          <p>{t('auth.verifyEmail.help')}</p>
          <Link to="/support">{t('auth.verifyEmail.contactSupport')}</Link>
        </div>
      </div>
    </AuthLayout>
  );
};
```

---

## Password Reset Flow

### Forgot Password Component

```typescript
// components/pages/ForgotPasswordPage.tsx
const ForgotPasswordPage: React.FC = () => {
  const { t } = useTranslation();
  const { requestPasswordReset, isLoading, error } = useAuth();
  
  const [isEmailSent, setIsEmailSent] = useState(false);
  const [email, setEmail] = useState('');

  const {
    register,
    handleSubmit,
    formState: { errors },
    setError: setFormError,
  } = useForm<ForgotPasswordFormData>({
    resolver: zodResolver(forgotPasswordSchema),
  });

  const onSubmit = async (data: ForgotPasswordFormData) => {
    try {
      await requestPasswordReset(data.email);
      setEmail(data.email);
      setIsEmailSent(true);
    } catch (err) {
      if (err instanceof ApiError) {
        setFormError('root', { message: err.message });
      }
    }
  };

  if (isEmailSent) {
    return (
      <AuthLayout title={t('auth.passwordReset.title')}>
        <div className="password-reset-sent">
          <div className="reset-icon">
            <Icon name="mail-sent" size="xl" />
          </div>
          
          <h2>{t('auth.passwordReset.emailSent')}</h2>
          
          <p className="reset-message">
            {t('auth.passwordReset.emailSentMessage', { email })}
          </p>

          <div className="reset-actions">
            <Button onClick={() => window.location.href = '/auth/login'>
              {t('auth.backToLogin')}
            </Button>
            
            <Button
              variant="ghost"
              onClick={() => setIsEmailSent(false)}
            >
              {t('auth.passwordReset.tryAgain')}
            </Button>
          </div>
        </div>
      </AuthLayout>
    );
  }

  return (
    <AuthLayout title={t('auth.passwordReset.title')}>
      <form onSubmit={handleSubmit(onSubmit)} className="forgot-password-form">
        <p className="form-description">
          {t('auth.passwordReset.description')}
        </p>

        <FormField
          label={t('auth.email')}
          error={errors.email?.message}
        >
          <Input
            type="email"
            {...register('email')}
            placeholder={t('auth.emailPlaceholder')}
            autoComplete="email"
          />
        </FormField>

        {error && (
          <Alert variant="error" className="reset-error">
            {error}
          </Alert>
        )}

        <Button
          type="submit"
          variant="primary"
          fullWidth
          disabled={isLoading}
          className="reset-button"
        >
          {isLoading ? <Spinner size="sm" /> : t('auth.passwordReset.sendReset')}
        </Button>

        <div className="forgot-password-footer">
          <Link to="/auth/login">{t('auth.backToLogin')}</Link>
        </div>
      </form>
    </AuthLayout>
  );
};
```

### Reset Password Component

```typescript
// components/pages/ResetPasswordPage.tsx
const ResetPasswordPage: React.FC = () => {
  const { t } = useTranslation();
  const navigate = useNavigate();
  const { resetPassword, isLoading, error } = useAuth();
  
  const { token } = useParams<{ token: string }>();
  const [isReset, setIsReset] = useState(false);

  const {
    register,
    handleSubmit,
    formState: { errors },
    setError: setFormError,
    watch,
  } = useForm<ResetPasswordFormData>({
    resolver: zodResolver(resetPasswordSchema),
  });

  const password = watch('password');

  useEffect(() => {
    if (!token) {
      navigate('/auth/forgot-password');
    }
  }, [token, navigate]);

  const onSubmit = async (data: ResetPasswordFormData) => {
    try {
      await resetPassword({ token: token!, ...data });
      setIsReset(true);
    } catch (err) {
      if (err instanceof ApiError) {
        setFormError('root', { message: err.message });
      }
    }
  };

  if (isReset) {
    return (
      <AuthLayout title={t('auth.passwordReset.title')}>
        <div className="password-reset-success">
          <div className="success-icon">
            <Icon name="check-circle" color="success" size="xl" />
          </div>
          
          <h2>{t('auth.passwordReset.success')}</h2>
          
          <p>{t('auth.passwordReset.successMessage')}</p>

          <Button onClick={() => navigate('/auth/login')}>
            {t('auth.signIn')}
          </Button>
        </div>
      </AuthLayout>
    );
  }

  return (
    <AuthLayout title={t('auth.passwordReset.title')}>
      <form onSubmit={handleSubmit(onSubmit)} className="reset-password-form">
        <FormField
          label={t('auth.newPassword')}
          error={errors.password?.message}
        >
          <PasswordInput
            {...register('password')}
            placeholder={t('auth.newPasswordPlaceholder')}
            autoComplete="new-password"
            strengthIndicator
          />
        </FormField>

        <FormField
          label={t('auth.confirmPassword')}
          error={errors.confirmPassword?.message}
        >
          <PasswordInput
            {...register('confirmPassword')}
            placeholder={t('auth.confirmPasswordPlaceholder')}
            autoComplete="new-password"
          />
        </FormField>

        {error && (
          <Alert variant="error" className="reset-error">
            {error}
          </Alert>
        )}

        <Button
          type="submit"
          variant="primary"
          fullWidth
          disabled={isLoading}
          className="reset-button"
        >
          {isLoading ? <Spinner size="sm" /> : t('auth.passwordReset.resetPassword')}
        </Button>
      </form>
    </AuthLayout>
  );
};
```

---

## Session Management

### Token Refresh Interceptor

```typescript
// services/authInterceptor.ts
class AuthInterceptor {
  private isRefreshing = false;
  private refreshSubscribers: Array<(token: string) => void> = [];

  constructor(private apiClient: ApiClient) {
    this.setupInterceptors();
  }

  private setupInterceptors() {
    // Request interceptor
    this.apiClient.addRequestInterceptor((config) => {
      const token = tokenService.getAccessToken();
      if (token) {
        config.headers.Authorization = `Bearer ${token}`;
      }
      return config;
    });

    // Response interceptor
    this.apiClient.addResponseInterceptor(
      (response) => response,
      async (error) => {
        const originalRequest = error.config;

        if (error.response?.status === 401 && !originalRequest._retry) {
          if (this.isRefreshing) {
            // Queue the request while token is being refreshed
            return new Promise((resolve) => {
              this.refreshSubscribers.push((token) => {
                originalRequest.headers.Authorization = `Bearer ${token}`;
                resolve(this.apiClient.request(originalRequest));
              });
            });
          }

          originalRequest._retry = true;
          this.isRefreshing = true;

          try {
            const refreshToken = tokenService.getRefreshToken();
            if (!refreshToken) {
              throw new Error('No refresh token available');
            }

            const response = await this.apiClient.request({
              url: '/auth/refresh',
              method: 'POST',
              data: { refreshToken },
            });

            const { accessToken } = response.data;
            tokenService.setTokens(accessToken, refreshToken);

            // Retry all queued requests
            this.refreshSubscribers.forEach((callback) => callback(accessToken));
            this.refreshSubscribers = [];

            // Retry the original request
            originalRequest.headers.Authorization = `Bearer ${accessToken}`;
            return this.apiClient.request(originalRequest);
          } catch (refreshError) {
            // Refresh failed, logout user
            this.refreshSubscribers = [];
            window.location.href = '/auth/login';
            return Promise.reject(refreshError);
          } finally {
            this.isRefreshing = false;
          }
        }

        return Promise.reject(error);
      }
    );
  }
}

export const authInterceptor = new AuthInterceptor(apiClient);
```

### Activity Tracker

```typescript
// services/activityTracker.ts
class ActivityTracker {
  private readonly INACTIVITY_TIMEOUT = 30 * 60 * 1000; // 30 minutes
  private readonly WARNING_TIMEOUT = 25 * 60 * 1000; // 25 minutes
  private lastActivity = Date.now();
  private warningTimeoutId: number | null = null;
  private logoutTimeoutId: number | null = null;

  constructor() {
    this.setupEventListeners();
    this.startInactivityTimer();
  }

  private setupEventListeners() {
    const events = [
      'mousedown',
      'mousemove',
      'keypress',
      'scroll',
      'touchstart',
      'click',
    ];

    events.forEach((event) => {
      document.addEventListener(event, this.handleActivity.bind(this), true);
    });

    window.addEventListener('beforeunload', this.handleBeforeUnload.bind(this));
  }

  private handleActivity() {
    this.lastActivity = Date.now();
    this.resetTimers();
  }

  private resetTimers() {
    if (this.warningTimeoutId) {
      clearTimeout(this.warningTimeoutId);
    }
    if (this.logoutTimeoutId) {
      clearTimeout(this.logoutTimeoutId);
    }

    this.startInactivityTimer();
  }

  private startInactivityTimer() {
    this.warningTimeoutId = window.setTimeout(() => {
      this.showInactivityWarning();
    }, this.WARNING_TIMEOUT);

    this.logoutTimeoutId = window.setTimeout(() => {
      this.handleInactivityLogout();
    }, this.INACTIVITY_TIMEOUT);
  }

  private showInactivityWarning() {
    // Show inactivity warning dialog
    const warningDialog = document.createElement('div');
    warningDialog.className = 'inactivity-warning';
    warningDialog.innerHTML = `
      <div class="warning-content">
        <h3>Session Expiring Soon</h3>
        <p>Your session will expire in 5 minutes due to inactivity.</p>
        <button id="extend-session">Extend Session</button>
      </div>
    `;
    
    document.body.appendChild(warningDialog);

    document.getElementById('extend-session')?.addEventListener('click', () => {
      document.body.removeChild(warningDialog);
      this.handleActivity();
    });
  }

  private handleInactivityLogout() {
    // Logout user due to inactivity
    const { logout } = useAuth.getState();
    logout();
  }

  private handleBeforeUnload() {
    // Save last activity time
    localStorage.setItem('lastActivity', this.lastActivity.toString());
  }

  getLastActivity(): number {
    return this.lastActivity;
  }
}

export const activityTracker = new ActivityTracker();
```

---

## Authorization Components

### Permission Guard

```typescript
// components/PermissionGuard.tsx
interface PermissionGuardProps {
  permissions: string | string[];
  operator?: 'AND' | 'OR';
  fallback?: React.ReactNode;
  children: React.ReactNode;
}

const PermissionGuard: React.FC<PermissionGuardProps> = ({
  permissions,
  operator = 'AND',
  fallback = null,
  children,
}) => {
  const { permissions: userPermissions } = useAuth();

  const hasPermission = useMemo(() => {
    const requiredPermissions = Array.isArray(permissions)
      ? permissions
      : [permissions];

    if (operator === 'OR') {
      return requiredPermissions.some(permission =>
        userPermissions.includes(permission)
      );
    }

    return requiredPermissions.every(permission =>
      userPermissions.includes(permission)
    );
  }, [permissions, operator, userPermissions]);

  if (!hasPermission) {
    return <>{fallback}</>;
  }

  return <>{children}</>;
};

// Usage examples
<PermissionGuard permissions="admin:users:read">
  <UserManagement />
</PermissionGuard>

<PermissionGuard 
  permissions={["content:create", "content:update"]} 
  operator="OR"
  fallback={<NoAccessMessage />}
>
  <ContentEditor />
</PermissionGuard>
```

### Role Guard

```typescript
// components/RoleGuard.tsx
interface RoleGuardProps {
  roles: string | string[];
  operator?: 'AND' | 'OR';
  fallback?: React.ReactNode;
  children: React.ReactNode;
}

const RoleGuard: React.FC<RoleGuardProps> = ({
  roles,
  operator = 'AND',
  fallback = null,
  children,
}) => {
  const { roles: userRoles } = useAuth();

  const hasRole = useMemo(() => {
    const requiredRoles = Array.isArray(roles) ? roles : [roles];

    if (operator === 'OR') {
      return requiredRoles.some(role => userRoles.includes(role));
    }

    return requiredRoles.every(role => userRoles.includes(role));
  }, [roles, operator, userRoles]);

  if (!hasRole) {
    return <>{fallback}</>;
  }

  return <>{children}</>;
};

// Usage examples
<RoleGuard roles="admin">
  <AdminDashboard />
</RoleGuard>

<RoleGuard 
  roles={["editor", "moderator"]} 
  operator="OR"
  fallback={<NoAccessMessage />}
>
  <ContentModeration />
</RoleGuard>
```

### Conditional Rendering Hook

```typescript
// hooks/useAuthorization.ts
export const useAuthorization = () => {
  const { permissions, roles } = useAuth();

  const hasPermission = useCallback(
    (requiredPermissions: string | string[], operator: 'AND' | 'OR' = 'AND') => {
      const required = Array.isArray(requiredPermissions)
        ? requiredPermissions
        : [requiredPermissions];

      if (operator === 'OR') {
        return required.some(permission => permissions.includes(permission));
      }

      return required.every(permission => permissions.includes(permission));
    },
    [permissions]
  );

  const hasRole = useCallback(
    (requiredRoles: string | string[], operator: 'AND' | 'OR' = 'AND') => {
      const required = Array.isArray(requiredRoles) ? requiredRoles : [requiredRoles];

      if (operator === 'OR') {
        return required.some(role => roles.includes(role));
      }

      return required.every(role => roles.includes(role));
    },
    [roles]
  );

  const canAccessRoute = useCallback(
    (routePermissions?: string[], routeRoles?: string[]) => {
      if (!routePermissions && !routeRoles) {
        return true;
      }

      const hasRequiredPermission = routePermissions
        ? hasPermission(routePermissions)
        : true;
      const hasRequiredRole = routeRoles ? hasRole(routeRoles) : true;

      return hasRequiredPermission && hasRequiredRole;
    },
    [hasPermission, hasRole]
  );

  return {
    hasPermission,
    hasRole,
    canAccessRoute,
  };
};
```

---

## Permission-Based UI

### Conditional Menu Items

```typescript
// components/NavigationMenu.tsx
const NavigationMenu: React.FC = () => {
  const { hasPermission, hasRole } = useAuthorization();

  const menuItems = useMemo(() => [
    {
      label: 'Dashboard',
      href: '/dashboard',
      icon: 'dashboard',
    },
    {
      label: 'Search',
      href: '/search',
      icon: 'search',
    },
    {
      label: 'Documentation',
      href: '/documentation',
      icon: 'book',
    },
    {
      label: 'Admin',
      href: '/admin',
      icon: 'settings',
      condition: () => hasRole('admin'),
    },
    {
      label: 'User Management',
      href: '/admin/users',
      icon: 'users',
      condition: () => hasPermission('admin:users:read'),
    },
    {
      label: 'Analytics',
      href: '/admin/analytics',
      icon: 'chart',
      condition: () => hasPermission(['analytics:read', 'admin:analytics']),
      operator: 'OR' as const,
    },
  ], [hasPermission, hasRole]);

  return (
    <nav className="navigation-menu">
      {menuItems.map((item) => {
        if (item.condition && !item.condition()) {
          return null;
        }

        return (
          <MenuItem
            key={item.href}
            href={item.href}
            icon={item.icon}
            label={item.label}
          />
        );
      })}
    </nav>
  );
};
```

### Conditional Actions

```typescript
// components/ContentActions.tsx
interface ContentActionsProps {
  content: ContentItem;
  onEdit?: () => void;
  onDelete?: () => void;
  onShare?: () => void;
}

const ContentActions: React.FC<ContentActionsProps> = ({
  content,
  onEdit,
  onDelete,
  onShare,
}) => {
  const { hasPermission } = useAuthorization();
  const { user } = useAuth();

  const canEdit = useMemo(() => {
    if (content.createdBy === user?.id) {
      return true;
    }
    return hasPermission(['content:update', 'admin:content']);
  }, [content.createdBy, user?.id, hasPermission]);

  const canDelete = useMemo(() => {
    if (content.createdBy === user?.id) {
      return true;
    }
    return hasPermission(['content:delete', 'admin:content']);
  }, [content.createdBy, user?.id, hasPermission]);

  const canShare = hasPermission('content:share');

  return (
    <div className="content-actions">
      {canEdit && (
        <ActionButton
          icon="edit"
          label="Edit"
          onClick={onEdit}
        />
      )}
      
      {canShare && (
        <ActionButton
          icon="share"
          label="Share"
          onClick={onShare}
        />
      )}
      
      {canDelete && (
        <ActionButton
          icon="delete"
          label="Delete"
          onClick={onDelete}
          variant="danger"
        />
      )}
    </div>
  );
};
```

---

## Security Best Practices

### Input Validation

```typescript
// utils/validation.ts
export const sanitizeInput = (input: string): string => {
  return input
    .trim()
    .replace(/[<>]/g, '') // Remove potential HTML tags
    .replace(/javascript:/gi, '') // Remove potential XSS
    .replace(/on\w+=/gi, ''); // Remove potential event handlers
};

export const validateEmail = (email: string): boolean => {
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  return emailRegex.test(email);
};

export const validatePassword = (password: string): PasswordValidationResult => {
  const result: PasswordValidationResult = {
    isValid: true,
    errors: [],
  };

  if (password.length < 8) {
    result.isValid = false;
    result.errors.push('Password must be at least 8 characters long');
  }

  if (!/[A-Z]/.test(password)) {
    result.isValid = false;
    result.errors.push('Password must contain at least one uppercase letter');
  }

  if (!/[a-z]/.test(password)) {
    result.isValid = false;
    result.errors.push('Password must contain at least one lowercase letter');
  }

  if (!/\d/.test(password)) {
    result.isValid = false;
    result.errors.push('Password must contain at least one number');
  }

  if (!/[!@#$%^&*]/.test(password)) {
    result.isValid = false;
    result.errors.push('Password must contain at least one special character');
  }

  return result;
};
```

### CSRF Protection

```typescript
// services/csrfProtection.ts
class CSRFProtection {
  private token: string | null = null;

  async getToken(): Promise<string> {
    if (!this.token) {
      const response = await fetch('/api/csrf-token', {
        credentials: 'include',
      });
      const { token } = await response.json();
      this.token = token;
    }
    return this.token;
  }

  async addCSRFHeader(headers: Record<string, string>): Promise<void> {
    const token = await this.getToken();
    headers['X-CSRF-Token'] = token;
  }
}

export const csrfProtection = new CSRFProtection();
```

### Content Security Policy

```typescript
// utils/csp.ts
export const generateCSPNonce = (): string => {
  return btoa(crypto.getRandomValues(new Uint8Array(16)).join(''));
};

export const setupCSP = () => {
  const nonce = generateCSPNonce();
  
  const csp = [
    "default-src 'self'",
    "script-src 'self' 'nonce-" + nonce + "'",
    "style-src 'self' 'nonce-" + nonce + "'",
    "img-src 'self' data: https:",
    "font-src 'self'",
    "connect-src 'self' https://api.docverse.ai",
    "frame-ancestors 'none'",
    "base-uri 'self'",
    "form-action 'self'",
  ].join('; ');

  // Add CSP meta tag
  const meta = document.createElement('meta');
  meta.httpEquiv = 'Content-Security-Policy';
  meta.content = csp;
  document.head.appendChild(meta);

  return nonce;
};
```

### Secure Storage

```typescript
// utils/secureStorage.ts
class SecureStorage {
  private readonly encryptionKey: string;

  constructor() {
    this.encryptionKey = this.generateKey();
  }

  private generateKey(): string {
    const key = localStorage.getItem('encryption_key');
    if (key) {
      return key;
    }

    const newKey = crypto.getRandomValues(new Uint8Array(32)).join('');
    localStorage.setItem('encryption_key', newKey);
    return newKey;
  }

  async encrypt(data: string): Promise<string> {
    const encoder = new TextEncoder();
    const dataBuffer = encoder.encode(data);
    const keyBuffer = encoder.encode(this.encryptionKey);

    const key = await crypto.subtle.importKey(
      'raw',
      keyBuffer,
      { name: 'AES-GCM' },
      false,
      ['encrypt']
    );

    const iv = crypto.getRandomValues(new Uint8Array(12));
    const encrypted = await crypto.subtle.encrypt(
      { name: 'AES-GCM', iv },
      key,
      dataBuffer
    );

    const combined = new Uint8Array(iv.length + encrypted.byteLength);
    combined.set(iv);
    combined.set(new Uint8Array(encrypted), iv.length);

    return btoa(String.fromCharCode(...combined));
  }

  async decrypt(encryptedData: string): Promise<string> {
    const combined = new Uint8Array(
      atob(encryptedData).split('').map(char => char.charCodeAt(0))
    );

    const iv = combined.slice(0, 12);
    const encrypted = combined.slice(12);

    const encoder = new TextEncoder();
    const keyBuffer = encoder.encode(this.encryptionKey);

    const key = await crypto.subtle.importKey(
      'raw',
      keyBuffer,
      { name: 'AES-GCM' },
      false,
      ['decrypt']
    );

    const decrypted = await crypto.subtle.decrypt(
      { name: 'AES-GCM', iv },
      key,
      encrypted
    );

    return new TextDecoder().decode(decrypted);
  }

  async setItem(key: string, value: string): Promise<void> {
    const encrypted = await this.encrypt(value);
    localStorage.setItem(key, encrypted);
  }

  async getItem(key: string): Promise<string | null> {
    const encrypted = localStorage.getItem(key);
    if (!encrypted) {
      return null;
    }

    try {
      return await this.decrypt(encrypted);
    } catch {
      return null;
    }
  }

  removeItem(key: string): void {
    localStorage.removeItem(key);
  }
}

export const secureStorage = new SecureStorage();
```

---

## Conclusion

This authentication and authorization architecture provides a comprehensive security framework for the DocVerse-AI platform. The implementation ensures:

1. **Secure Authentication**: JWT-based authentication with refresh tokens
2. **Flexible Authorization**: Role-based and permission-based access control
3. **Session Management**: Automatic token refresh and activity tracking
4. **Security Best Practices**: Input validation, CSRF protection, and secure storage
5. **User Experience**: Smooth flows with proper error handling and feedback

The architecture is designed to be scalable and maintainable, with clear separation of concerns between authentication, authorization, and UI components.