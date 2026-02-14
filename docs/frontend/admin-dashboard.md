# DocVerse-AI Admin Dashboard Components

## Table of Contents
1. [Admin Dashboard Architecture](#admin-dashboard-architecture)
2. [Analytics Dashboard](#analytics-dashboard)
3. [User Management](#user-management)
4. [Content Management](#content-management)
5. [System Monitoring](#system-monitoring)
6. [Security Dashboard](#security-dashboard)
7. [Settings Management](#settings-management)
8. [Admin Permissions](#admin-permissions)

---

## Admin Dashboard Architecture

### State Management

```typescript
// store/slices/adminSlice.ts
interface AdminState {
  analytics: {
    overview: AnalyticsOverview | null;
    usage: UsageMetrics[];
    performance: PerformanceMetrics[];
    loading: boolean;
    error: string | null;
    dateRange: DateRange;
  };
  users: {
    items: AdminUser[];
    loading: boolean;
    error: string | null;
    pagination: PaginationState;
    filters: UserFilters;
    selectedUser: AdminUser | null;
  };
  content: {
    items: AdminContent[];
    loading: boolean;
    error: string | null;
    pagination: PaginationState;
    filters: ContentFilters;
    selectedContent: AdminContent | null;
  };
  system: {
    health: SystemHealth | null;
    logs: SystemLog[];
    alerts: SystemAlert[];
    loading: boolean;
    error: string | null;
  };
  security: {
    threats: SecurityThreat[];
    sessions: ActiveSession[];
    incidents: SecurityIncident[];
    loading: boolean;
    error: string | null;
  };
  settings: {
    general: GeneralSettings | null;
    security: SecuritySettings | null;
    notifications: NotificationSettings | null;
    integrations: IntegrationSettings | null;
    loading: boolean;
    error: string | null;
  };
}

interface AnalyticsOverview {
  totalUsers: number;
  activeUsers: number;
  totalContent: number;
  totalSearches: number;
  averageResponseTime: number;
  systemUptime: number;
  errorRate: number;
  popularTechnologies: TechnologyStats[];
  userGrowth: UserGrowthData[];
  searchTrends: SearchTrendData[];
}

interface AdminUser {
  id: string;
  email: string;
  username: string;
  firstName: string;
  lastName: string;
  avatar?: string;
  roles: string[];
  permissions: string[];
  status: 'active' | 'inactive' | 'suspended' | 'locked';
  tenantId: string;
  lastLoginAt: string;
  createdAt: string;
  updatedAt: string;
  subscription: SubscriptionInfo;
  usage: UserUsageStats;
}

interface AdminContent {
  id: string;
  title: string;
  type: string;
  technology: TechnologyInfo;
  version: string;
  status: 'active' | 'inactive' | 'pending' | 'flagged';
  quality: QualityMetrics;
  analytics: ContentAnalytics;
  createdAt: string;
  updatedAt: string;
  createdBy: string;
  source: ContentSourceInfo;
}

interface SystemHealth {
  status: 'healthy' | 'warning' | 'critical';
  services: ServiceHealth[];
  metrics: SystemMetrics;
  lastChecked: string;
}

interface SecurityThreat {
  id: string;
  type: string;
  severity: 'low' | 'medium' | 'high' | 'critical';
  description: string;
  source: string;
  target: string;
  status: 'active' | 'mitigated' | 'false_positive';
  detectedAt: string;
  mitigatedAt?: string;
  details: ThreatDetails;
}
```

### RTK Query API

```typescript
// store/api/adminApi.ts
export const adminApi = createApi({
  reducerPath: 'adminApi',
  baseQuery: fetchBaseQuery({
    baseUrl: '/api/v1/admin',
    prepareHeaders: (headers, { getState }) => {
      const token = (getState() as RootState).auth.token;
      if (token) {
        headers.set('authorization', `Bearer ${token}`);
      }
      return headers;
    },
  }),
  tagTypes: ['User', 'Content', 'Analytics', 'System', 'Security', 'Settings'],
  endpoints: (builder) => ({
    // Analytics endpoints
    getAnalyticsOverview: builder.query<AnalyticsOverview, DateRange>({
      query: (dateRange) => ({
        url: '/analytics/overview',
        params: dateRange,
      }),
      providesTags: ['Analytics'],
    }),
    getUsageMetrics: builder.query<UsageMetrics[], DateRange>({
      query: (dateRange) => ({
        url: '/analytics/usage',
        params: dateRange,
      }),
      providesTags: ['Analytics'],
    }),
    getPerformanceMetrics: builder.query<PerformanceMetrics[], DateRange>({
      query: (dateRange) => ({
        url: '/analytics/performance',
        params: dateRange,
      }),
      providesTags: ['Analytics'],
    }),

    // User management endpoints
    getUsers: builder.query<AdminUser[], UserQueryParams>({
      query: (params) => ({
        url: '/users',
        params,
      }),
      providesTags: ['User'],
    }),
    getUser: builder.query<AdminUser, string>({
      query: (id) => `/users/${id}`,
      providesTags: (result, error, id) => [{ type: 'User', id }],
    }),
    updateUser: builder.mutation<AdminUser, UpdateUserRequest>({
      query: ({ id, ...patch }) => ({
        url: `/users/${id}`,
        method: 'PATCH',
        body: patch,
      }),
      invalidatesTags: (result, error, { id }) => [{ type: 'User', id }],
    }),
    suspendUser: builder.mutation<AdminUser, string>({
      query: (id) => ({
        url: `/users/${id}/suspend`,
        method: 'POST',
      }),
      invalidatesTags: (result, error, id) => [{ type: 'User', id }],
    }),
    deleteUser: builder.mutation<void, string>({
      query: (id) => ({
        url: `/users/${id}`,
        method: 'DELETE',
      }),
      invalidatesTags: ['User'],
    }),

    // Content management endpoints
    getContent: builder.query<AdminContent[], ContentQueryParams>({
      query: (params) => ({
        url: '/content',
        params,
      }),
      providesTags: ['Content'],
    }),
    updateContentStatus: builder.mutation<AdminContent, UpdateContentStatusRequest>({
      query: ({ id, status }) => ({
        url: `/content/${id}/status`,
        method: 'PATCH',
        body: { status },
      }),
      invalidatesTags: (result, error, { id }) => [{ type: 'Content', id }],
    }),

    // System monitoring endpoints
    getSystemHealth: builder.query<SystemHealth, void>({
      query: () => '/system/health',
      providesTags: ['System'],
    }),
    getSystemLogs: builder.query<SystemLog[], LogQueryParams>({
      query: (params) => ({
        url: '/system/logs',
        params,
      }),
      providesTags: ['System'],
    }),
    getSystemAlerts: builder.query<SystemAlert[], AlertQueryParams>({
      query: (params) => ({
        url: '/system/alerts',
        params,
      }),
      providesTags: ['System'],
    }),

    // Security endpoints
    getSecurityThreats: builder.query<SecurityThreat[], ThreatQueryParams>({
      query: (params) => ({
        url: '/security/threats',
        params,
      }),
      providesTags: ['Security'],
    }),
    getActiveSessions: builder.query<ActiveSession[], SessionQueryParams>({
      query: (params) => ({
        url: '/security/sessions',
        params,
      }),
      providesTags: ['Security'],
    }),
    getSecurityIncidents: builder.query<SecurityIncident[], IncidentQueryParams>({
      query: (params) => ({
        url: '/security/incidents',
        params,
      }),
      providesTags: ['Security'],
    }),

    // Settings endpoints
    getGeneralSettings: builder.query<GeneralSettings, void>({
      query: () => '/settings/general',
      providesTags: ['Settings'],
    }),
    updateGeneralSettings: builder.mutation<GeneralSettings, Partial<GeneralSettings>>({
      query: (settings) => ({
        url: '/settings/general',
        method: 'PATCH',
        body: settings,
      }),
      invalidatesTags: ['Settings'],
    }),
  }),
});
```

---

## Analytics Dashboard

### Analytics Overview

```typescript
// components/organisms/AnalyticsOverview.tsx
interface AnalyticsOverviewProps {
  dateRange: DateRange;
  onDateRangeChange: (range: DateRange) => void;
}

const AnalyticsOverview: React.FC<AnalyticsOverviewProps> = ({
  dateRange,
  onDateRangeChange,
}) => {
  const { t } = useTranslation();
  const { data: overview, loading, error } = useGetAnalyticsOverviewQuery(dateRange);

  if (loading) {
    return <AnalyticsOverviewSkeleton />;
  }

  if (error) {
    return <ErrorMessage error={error} />;
  }

  if (!overview) {
    return <EmptyState title={t('admin.noDataAvailable')} />;
  }

  return (
    <div className="analytics-overview">
      <div className="analytics-overview__header">
        <h2>{t('admin.analytics.overview')}</h2>
        
        <DateRangePicker
          value={dateRange}
          onChange={onDateRangeChange}
        />
      </div>

      <div className="analytics-overview__metrics">
        <MetricCard
          title={t('admin.analytics.totalUsers')}
          value={overview.totalUsers}
          change={overview.userGrowth[overview.userGrowth.length - 1]?.growth}
          icon="users"
          color="blue"
        />
        
        <MetricCard
          title={t('admin.analytics.activeUsers')}
          value={overview.activeUsers}
          change={calculateActiveUserGrowth(overview)}
          icon="user-active"
          color="green"
        />
        
        <MetricCard
          title={t('admin.analytics.totalContent')}
          value={overview.totalContent}
          change={calculateContentGrowth(overview)}
          icon="content"
          color="purple"
        />
        
        <MetricCard
          title={t('admin.analytics.totalSearches')}
          value={overview.totalSearches}
          change={calculateSearchGrowth(overview)}
          icon="search"
          color="orange"
        />
        
        <MetricCard
          title={t('admin.analytics.averageResponseTime')}
          value={`${overview.averageResponseTime}ms`}
          change={calculateResponseTimeChange(overview)}
          icon="clock"
          color="red"
        />
        
        <MetricCard
          title={t('admin.analytics.systemUptime')}
          value={`${overview.systemUptime}%`}
          change={calculateUptimeChange(overview)}
          icon="server"
          color="green"
        />
      </div>

      <div className="analytics-overview__charts">
        <div className="analytics-overview__chart">
          <h3>{t('admin.analytics.userGrowth')}</h3>
          <UserGrowthChart data={overview.userGrowth} />
        </div>
        
        <div className="analytics-overview__chart">
          <h3>{t('admin.analytics.searchTrends')}</h3>
          <SearchTrendsChart data={overview.searchTrends} />
        </div>
      </div>

      <div className="analytics-overview__technologies">
        <h3>{t('admin.analytics.popularTechnologies')}</h3>
        <TechnologyList technologies={overview.popularTechnologies} />
      </div>
    </div>
  );
};
```

### Metric Card Component

```typescript
// components/molecules/MetricCard.tsx
interface MetricCardProps {
  title: string;
  value: string | number;
  change?: number;
  icon: string;
  color: 'blue' | 'green' | 'purple' | 'orange' | 'red';
  loading?: boolean;
}

const MetricCard: React.FC<MetricCardProps> = ({
  title,
  value,
  change,
  icon,
  color,
  loading = false,
}) => {
  const formatValue = (val: string | number): string => {
    if (typeof val === 'number') {
      return val.toLocaleString();
    }
    return val;
  };

  const getChangeColor = (change?: number): string => {
    if (!change) return 'text-gray-500';
    return change > 0 ? 'text-green-600' : 'text-red-600';
  };

  const getChangeIcon = (change?: number): string => {
    if (!change) return 'minus';
    return change > 0 ? 'trending-up' : 'trending-down';
  };

  return (
    <Card className={cn('metric-card', `metric-card--${color}`)}>
      <CardContent className="metric-card__content">
        <div className="metric-card__header">
          <div className="metric-card__icon">
            <Icon name={icon} size="lg" />
          </div>
          
          {change !== undefined && (
            <div className={cn('metric-card__change', getChangeColor(change))}>
              <Icon name={getChangeIcon(change)} size="sm" />
              <span>{Math.abs(change)}%</span>
            </div>
          )}
        </div>
        
        <div className="metric-card__body">
          <div className="metric-card__title">{title}</div>
          <div className="metric-card__value">
            {loading ? <Skeleton width={100} /> : formatValue(value)}
          </div>
        </div>
      </CardContent>
    </Card>
  );
};
```

### User Growth Chart

```typescript
// components/organisms/UserGrowthChart.tsx
interface UserGrowthChartProps {
  data: UserGrowthData[];
  height?: number;
}

const UserGrowthChart: React.FC<UserGrowthChartProps> = ({
  data,
  height = 300,
}) => {
  const { t } = useTranslation();

  const chartData = useMemo(() => {
    return data.map(item => ({
      date: new Date(item.date),
      users: item.totalUsers,
      newUsers: item.newUsers,
      growth: item.growth,
    }));
  }, [data]);

  return (
    <div className="user-growth-chart" style={{ height }}>
      <ResponsiveContainer width="100%" height="100%">
        <LineChart data={chartData}>
          <CartesianGrid strokeDasharray="3 3" />
          <XAxis
            dataKey="date"
            tickFormatter={(value) => formatDate(value, 'MMM dd')}
          />
          <YAxis />
          <Tooltip
            labelFormatter={(value) => formatDate(value, 'MMM dd, yyyy')}
            formatter={(value, name) => [
              value,
              name === 'users' ? t('admin.analytics.totalUsers') : t('admin.analytics.newUsers')
            ]}
          />
          <Legend />
          <Line
            type="monotone"
            dataKey="users"
            stroke="#3b82f6"
            strokeWidth={2}
            name={t('admin.analytics.totalUsers')}
          />
          <Line
            type="monotone"
            dataKey="newUsers"
            stroke="#10b981"
            strokeWidth={2}
            name={t('admin.analytics.newUsers')}
          />
        </LineChart>
      </ResponsiveContainer>
    </div>
  );
};
```

---

## User Management

### User Management Table

```typescript
// components/organisms/UserManagementTable.tsx
interface UserManagementTableProps {
  users: AdminUser[];
  loading?: boolean;
  onUserSelect: (user: AdminUser) => void;
  onUserUpdate: (userId: string, updates: Partial<AdminUser>) => void;
  onUserSuspend: (userId: string) => void;
  onUserDelete: (userId: string) => void;
}

const UserManagementTable: React.FC<UserManagementTableProps> = ({
  users,
  loading = false,
  onUserSelect,
  onUserUpdate,
  onUserSuspend,
  onUserDelete,
}) => {
  const { t } = useTranslation();
  const [selectedUsers, setSelectedUsers] = useState<string[]>([]);

  const handleSelectAll = (checked: boolean) => {
    if (checked) {
      setSelectedUsers(users.map(user => user.id));
    } else {
      setSelectedUsers([]);
    }
  };

  const handleSelectUser = (userId: string, checked: boolean) => {
    if (checked) {
      setSelectedUsers(prev => [...prev, userId]);
    } else {
      setSelectedUsers(prev => prev.filter(id => id !== userId));
    }
  };

  const handleBulkAction = (action: 'suspend' | 'delete') => {
    selectedUsers.forEach(userId => {
      if (action === 'suspend') {
        onUserSuspend(userId);
      } else {
        onUserDelete(userId);
      }
    });
    setSelectedUsers([]);
  };

  const columns: Column<AdminUser>[] = [
    {
      id: 'select',
      header: () => (
        <Checkbox
          checked={selectedUsers.length === users.length}
          onChange={handleSelectAll}
        />
      ),
      cell: (user) => (
        <Checkbox
          checked={selectedUsers.includes(user.id)}
          onChange={(checked) => handleSelectUser(user.id, checked)}
        />
      ),
    },
    {
      id: 'user',
      header: t('admin.users.user'),
      cell: (user) => (
        <div className="user-cell">
          <Avatar
            src={user.avatar}
            name={`${user.firstName} ${user.lastName}`}
            size="sm"
          />
          <div className="user-info">
            <div className="user-name">
              {user.firstName} {user.lastName}
            </div>
            <div className="user-email">{user.email}</div>
          </div>
        </div>
      ),
    },
    {
      id: 'roles',
      header: t('admin.users.roles'),
      cell: (user) => (
        <div className="roles-cell">
          {user.roles.map(role => (
            <Badge key={role} variant="secondary" size="sm">
              {role}
            </Badge>
          ))}
        </div>
      ),
    },
    {
      id: 'status',
      header: t('admin.users.status'),
      cell: (user) => (
        <Badge
          variant={getStatusVariant(user.status)}
          size="sm"
        >
          {t(`admin.users.statuses.${user.status}`)}
        </Badge>
      ),
    },
    {
      id: 'lastLogin',
      header: t('admin.users.lastLogin'),
      cell: (user) => (
        <span className="last-login">
          {formatRelativeTime(user.lastLoginAt)}
        </span>
      ),
    },
    {
      id: 'actions',
      header: t('common.actions'),
      cell: (user) => (
        <Dropdown
          trigger={
            <Button variant="ghost" size="sm">
              <Icon name="more-vertical" size="sm" />
            </Button>
          }
        >
          <DropdownItem onClick={() => onUserSelect(user)}>
            {t('common.view')}
          </DropdownItem>
          <DropdownItem onClick={() => onUserUpdate(user.id, { status: 'active' })}>
            {t('admin.users.activate')}
          </DropdownItem>
          <DropdownItem onClick={() => onUserSuspend(user.id)}>
            {t('admin.users.suspend')}
          </DropdownItem>
          <DropdownSeparator />
          <DropdownItem
            onClick={() => onUserDelete(user.id)}
            variant="danger"
          >
            {t('common.delete')}
          </DropdownItem>
        </Dropdown>
      ),
    },
  ];

  return (
    <div className="user-management-table">
      {selectedUsers.length > 0 && (
        <div className="bulk-actions">
          <span>{t('admin.users.selected', { count: selectedUsers.length })}</span>
          <Button
            variant="secondary"
            onClick={() => handleBulkAction('suspend')}
          >
            {t('admin.users.suspendSelected')}
          </Button>
          <Button
            variant="danger"
            onClick={() => handleBulkAction('delete')}
          >
            {t('admin.users.deleteSelected')}
          </Button>
        </div>
      )}

      <Table
        columns={columns}
        data={users}
        loading={loading}
        emptyState={
          <EmptyState
            icon="users"
            title={t('admin.users.noUsers')}
            description={t('admin.users.noUsersDescription')}
          />
        }
      />
    </div>
  );
};
```

### User Details Panel

```typescript
// components/organisms/UserDetailsPanel.tsx
interface UserDetailsPanelProps {
  user: AdminUser | null;
  isOpen: boolean;
  onClose: () => void;
  onUpdate: (userId: string, updates: Partial<AdminUser>) => void;
  onSuspend: (userId: string) => void;
  onDelete: (userId: string) => void;
}

const UserDetailsPanel: React.FC<UserDetailsPanelProps> = ({
  user,
  isOpen,
  onClose,
  onUpdate,
  onSuspend,
  onDelete,
}) => {
  const { t } = useTranslation();
  const [isEditing, setIsEditing] = useState(false);
  const [editedUser, setEditedUser] = useState<Partial<AdminUser>>({});

  useEffect(() => {
    if (user) {
      setEditedUser(user);
    }
  }, [user]);

  const handleSave = () => {
    if (user && editedUser) {
      onUpdate(user.id, editedUser);
      setIsEditing(false);
    }
  };

  const handleStatusChange = (status: AdminUser['status']) => {
    if (user) {
      if (status === 'suspended') {
        onSuspend(user.id);
      } else {
        onUpdate(user.id, { status });
      }
    }
  };

  if (!user) {
    return null;
  }

  return (
    <Drawer
      open={isOpen}
      onClose={onClose}
      position="right"
      size="lg"
      className="user-details-panel"
    >
      <DrawerHeader>
        <DrawerTitle>{t('admin.users.userDetails')}</DrawerTitle>
        
        <DrawerActions>
          {isEditing ? (
            <>
              <Button
                variant="ghost"
                onClick={() => setIsEditing(false)}
              >
                {t('common.cancel')}
              </Button>
              <Button onClick={handleSave}>
                {t('common.save')}
              </Button>
            </>
          ) : (
            <>
              <Button
                variant="ghost"
                onClick={() => setIsEditing(true)}
              >
                {t('common.edit')}
              </Button>
              <Button
                variant="ghost"
                onClick={onClose}
              >
                <Icon name="close" size="sm" />
              </Button>
            </>
          )}
        </DrawerActions>
      </DrawerHeader>

      <div className="user-details-content">
        <div className="user-details-header">
          <Avatar
            src={user.avatar}
            name={`${user.firstName} ${user.lastName}`}
            size="xl"
          />
          
          <div className="user-details-info">
            <h2>{user.firstName} {user.lastName}</h2>
            <p>{user.email}</p>
            
            <div className="user-details-status">
              <Badge variant={getStatusVariant(user.status)}>
                {t(`admin.users.statuses.${user.status}`)}
              </Badge>
            </div>
          </div>
        </div>

        <Tabs defaultValue="profile">
          <TabsList>
            <TabsTrigger value="profile">{t('admin.users.profile')}</TabsTrigger>
            <TabsTrigger value="usage">{t('admin.users.usage')}</TabsTrigger>
            <TabsTrigger value="security">{t('admin.users.security')}</TabsTrigger>
            <TabsTrigger value="subscription">{t('admin.users.subscription')}</TabsTrigger>
          </TabsList>

          <TabsContent value="profile">
            <div className="user-profile-section">
              <h3>{t('admin.users.basicInfo')}</h3>
              
              <div className="form-fields">
                <FormField
                  label={t('admin.users.firstName')}
                  disabled={!isEditing}
                >
                  <Input
                    value={editedUser.firstName || ''}
                    onChange={(e) => setEditedUser(prev => ({ ...prev, firstName: e.target.value }))}
                    disabled={!isEditing}
                  />
                </FormField>

                <FormField
                  label={t('admin.users.lastName')}
                  disabled={!isEditing}
                >
                  <Input
                    value={editedUser.lastName || ''}
                    onChange={(e) => setEditedUser(prev => ({ ...prev, lastName: e.target.value }))}
                    disabled={!isEditing}
                  />
                </FormField>

                <FormField
                  label={t('admin.users.email')}
                  disabled={!isEditing}
                >
                  <Input
                    value={editedUser.email || ''}
                    onChange={(e) => setEditedUser(prev => ({ ...prev, email: e.target.value }))}
                    disabled={!isEditing}
                  />
                </FormField>

                <FormField label={t('admin.users.roles')}>
                  <div className="user-roles">
                    {user.roles.map(role => (
                      <Badge key={role} variant="secondary">
                        {role}
                      </Badge>
                    ))}
                  </div>
                </FormField>
              </div>
            </div>
          </TabsContent>

          <TabsContent value="usage">
            <div className="user-usage-section">
              <h3>{t('admin.users.usageStats')}</h3>
              
              <div className="usage-metrics">
                <MetricCard
                  title={t('admin.users.searches')}
                  value={user.usage.searches}
                  icon="search"
                  color="blue"
                />
                
                <MetricCard
                  title={t('admin.users.bookmarks')}
                  value={user.usage.bookmarks}
                  icon="bookmark"
                  color="green"
                />
                
                <MetricCard
                  title={t('admin.users.comments')}
                  value={user.usage.comments}
                  icon="comment"
                  color="purple"
                />
              </div>
            </div>
          </TabsContent>

          <TabsContent value="security">
            <div className="user-security-section">
              <h3>{t('admin.users.securityInfo')}</h3>
              
              <div className="security-details">
                <div className="security-item">
                  <span>{t('admin.users.lastLogin')}:</span>
                  <span>{formatRelativeTime(user.lastLoginAt)}</span>
                </div>
                
                <div className="security-item">
                  <span>{t('admin.users.createdAt')}:</span>
                  <span>{formatDate(user.createdAt)}</span>
                </div>
              </div>
            </div>
          </TabsContent>

          <TabsContent value="subscription">
            <div className="user-subscription-section">
              <h3>{t('admin.users.subscriptionInfo')}</h3>
              
              <div className="subscription-details">
                <div className="subscription-item">
                  <span>{t('admin.users.plan')}:</span>
                  <span>{user.subscription.plan}</span>
                </div>
                
                <div className="subscription-item">
                  <span>{t('admin.users.status')}:</span>
                  <Badge variant={user.subscription.status === 'active' ? 'success' : 'secondary'}>
                    {user.subscription.status}
                  </Badge>
                </div>
              </div>
            </div>
          </TabsContent>
        </Tabs>
      </div>

      <DrawerFooter>
        <div className="user-details-actions">
          <Select
            value={user.status}
            onChange={(e) => handleStatusChange(e.target.value as AdminUser['status'])}
          >
            <option value="active">{t('admin.users.activate')}</option>
            <option value="inactive">{t('admin.users.deactivate')}</option>
            <option value="suspended">{t('admin.users.suspend')}</option>
          </Select>
          
          <Button
            variant="danger"
            onClick={() => onDelete(user.id)}
          >
            {t('common.delete')}
          </Button>
        </div>
      </DrawerFooter>
    </Drawer>
  );
};
```

---

## Content Management

### Content Management Table

```typescript
// components/organisms/ContentManagementTable.tsx
interface ContentManagementTableProps {
  content: AdminContent[];
  loading?: boolean;
  onContentSelect: (content: AdminContent) => void;
  onContentStatusUpdate: (contentId: string, status: AdminContent['status']) => void;
}

const ContentManagementTable: React.FC<ContentManagementTableProps> = ({
  content,
  loading = false,
  onContentSelect,
  onContentStatusUpdate,
}) => {
  const { t } = useTranslation();

  const columns: Column<AdminContent>[] = [
    {
      id: 'title',
      header: t('admin.content.title'),
      cell: (item) => (
        <div className="content-title-cell">
          <div className="content-title">{item.title}</div>
          <div className="content-type">{item.type}</div>
        </div>
      ),
    },
    {
      id: 'technology',
      header: t('admin.content.technology'),
      cell: (item) => (
        <div className="technology-cell">
          <span>{item.technology.name}</span>
          <VersionTag version={item.version} />
        </div>
      ),
    },
    {
      id: 'status',
      header: t('admin.content.status'),
      cell: (item) => (
        <Badge
          variant={getContentStatusVariant(item.status)}
          size="sm"
        >
          {t(`admin.content.statuses.${item.status}`)}
        </Badge>
      ),
    },
    {
      id: 'quality',
      header: t('admin.content.quality'),
      cell: (item) => (
        <div className="quality-cell">
          <RatingComponent
            value={item.quality.score}
            readonly
            size="sm"
            showCount={false}
          />
          <span className="quality-score">
            {item.quality.score.toFixed(1)}
          </span>
        </div>
      ),
    },
    {
      id: 'analytics',
      header: t('admin.content.analytics'),
      cell: (item) => (
        <div className="analytics-cell">
          <div className="analytics-item">
            <Icon name="eye" size="sm" />
            <span>{item.analytics.views}</span>
          </div>
          <div className="analytics-item">
            <Icon name="bookmark" size="sm" />
            <span>{item.analytics.bookmarks}</span>
          </div>
        </div>
      ),
    },
    {
      id: 'actions',
      header: t('common.actions'),
      cell: (item) => (
        <Dropdown
          trigger={
            <Button variant="ghost" size="sm">
              <Icon name="more-vertical" size="sm" />
            </Button>
          }
        >
          <DropdownItem onClick={() => onContentSelect(item)}>
            {t('common.view')}
          </DropdownItem>
          <DropdownItem onClick={() => onContentStatusUpdate(item.id, 'active')}>
            {t('admin.content.approve')}
          </DropdownItem>
          <DropdownItem onClick={() => onContentStatusUpdate(item.id, 'flagged')}>
            {t('admin.content.flag')}
          </DropdownItem>
          <DropdownSeparator />
          <DropdownItem
            onClick={() => onContentStatusUpdate(item.id, 'inactive')}
            variant="danger"
          >
            {t('admin.content.deactivate')}
          </DropdownItem>
        </Dropdown>
      ),
    },
  ];

  return (
    <div className="content-management-table">
      <Table
        columns={columns}
        data={content}
        loading={loading}
        emptyState={
          <EmptyState
            icon="content"
            title={t('admin.content.noContent')}
            description={t('admin.content.noContentDescription')}
          />
        }
      />
    </div>
  );
};
```

---

## System Monitoring

### System Health Dashboard

```typescript
// components/organisms/SystemHealthDashboard.tsx
const SystemHealthDashboard: React.FC = () => {
  const { t } = useTranslation();
  const { data: health, loading, error } = useGetSystemHealthQuery();

  if (loading) {
    return <SystemHealthSkeleton />;
  }

  if (error) {
    return <ErrorMessage error={error} />;
  }

  if (!health) {
    return <EmptyState title={t('admin.system.noHealthData')} />;
  }

  const getStatusColor = (status: string) => {
    switch (status) {
      case 'healthy': return 'green';
      case 'warning': return 'yellow';
      case 'critical': return 'red';
      default: return 'gray';
    }
  };

  return (
    <div className="system-health-dashboard">
      <div className="system-health-header">
        <h2>{t('admin.system.health')}</h2>
        
        <div className="system-status">
          <Badge
            variant={getStatusColor(health.status)}
            size="lg"
          >
            {t(`admin.system.statuses.${health.status}`)}
          </Badge>
          <span className="last-checked">
            {t('admin.system.lastChecked')}: {formatRelativeTime(health.lastChecked)}
          </span>
        </div>
      </div>

      <div className="system-health-services">
        <h3>{t('admin.system.services')}</h3>
        
        <div className="services-grid">
          {health.services.map((service) => (
            <ServiceHealthCard
              key={service.name}
              service={service}
            />
          ))}
        </div>
      </div>

      <div className="system-health-metrics">
        <h3>{t('admin.system.metrics')}</h3>
        
        <div className="metrics-grid">
          <MetricCard
            title={t('admin.system.cpuUsage')}
            value={`${health.metrics.cpuUsage}%`}
            icon="cpu"
            color="blue"
          />
          
          <MetricCard
            title={t('admin.system.memoryUsage')}
            value={`${health.metrics.memoryUsage}%`}
            icon="memory"
            color="green"
          />
          
          <MetricCard
            title={t('admin.system.diskUsage')}
            value={`${health.metrics.diskUsage}%`}
            icon="disk"
            color="orange"
          />
          
          <MetricCard
            title={t('admin.system.networkIO')}
            value={`${health.metrics.networkIO}MB/s`}
            icon="network"
            color="purple"
          />
        </div>
      </div>
    </div>
  );
};
```

### Service Health Card

```typescript
// components/molecules/ServiceHealthCard.tsx
interface ServiceHealthCardProps {
  service: ServiceHealth;
}

const ServiceHealthCard: React.FC<ServiceHealthCardProps> = ({
  service,
}) => {
  const { t } = useTranslation();

  const getStatusColor = (status: string) => {
    switch (status) {
      case 'healthy': return 'green';
      case 'warning': return 'yellow';
      case 'critical': return 'red';
      default: return 'gray';
    }
  };

  return (
    <Card className="service-health-card">
      <CardContent>
        <div className="service-health-header">
          <div className="service-name">{service.name}</div>
          <Badge
            variant={getStatusColor(service.status)}
            size="sm"
          >
            {t(`admin.system.statuses.${service.status}`)}
          </Badge>
        </div>
        
        <div className="service-health-details">
          <div className="service-metric">
            <span>{t('admin.system.uptime')}:</span>
            <span>{service.uptime}%</span>
          </div>
          
          <div className="service-metric">
            <span>{t('admin.system.responseTime')}:</span>
            <span>{service.responseTime}ms</span>
          </div>
          
          <div className="service-metric">
            <span>{t('admin.system.errorRate')}:</span>
            <span>{service.errorRate}%</span>
          </div>
        </div>
        
        {service.lastError && (
          <div className="service-error">
            <Icon name="alert" size="sm" />
            <span>{service.lastError}</span>
          </div>
        )}
      </CardContent>
    </Card>
  );
};
```

---

## Security Dashboard

### Security Threats Table

```typescript
// components/organisms/SecurityThreatsTable.tsx
const SecurityThreatsTable: React.FC = () => {
  const { t } = useTranslation();
  const { data: threats, loading } = useGetSecurityThreatsQuery({});

  const columns: Column<SecurityThreat>[] = [
    {
      id: 'type',
      header: t('admin.security.type'),
      cell: (threat) => (
        <Badge variant="outline" size="sm">
          {threat.type}
        </Badge>
      ),
    },
    {
      id: 'severity',
      header: t('admin.security.severity'),
      cell: (threat) => (
        <Badge
          variant={getSeverityVariant(threat.severity)}
          size="sm"
        >
          {t(`admin.security.severities.${threat.severity}`)}
        </Badge>
      ),
    },
    {
      id: 'description',
      header: t('admin.security.description'),
      cell: (threat) => (
        <div className="threat-description">
          {threat.description}
        </div>
      ),
    },
    {
      id: 'status',
      header: t('admin.security.status'),
      cell: (threat) => (
        <Badge
          variant={threat.status === 'active' ? 'danger' : 'success'}
          size="sm"
        >
          {t(`admin.security.statuses.${threat.status}`)}
        </Badge>
      ),
    },
    {
      id: 'detectedAt',
      header: t('admin.security.detectedAt'),
      cell: (threat) => (
        <span>{formatRelativeTime(threat.detectedAt)}</span>
      ),
    },
    {
      id: 'actions',
      header: t('common.actions'),
      cell: (threat) => (
        <div className="threat-actions">
          {threat.status === 'active' && (
            <Button
              variant="primary"
              size="sm"
              onClick={() => handleMitigateThreat(threat.id)}
            >
              {t('admin.security.mitigate')}
            </Button>
          )}
          
          <Button
            variant="ghost"
            size="sm"
            onClick={() => handleViewThreatDetails(threat)}
          >
            {t('common.view')}
          </Button>
        </div>
      ),
    },
  ];

  return (
    <div className="security-threats-table">
      <Table
        columns={columns}
        data={threats || []}
        loading={loading}
        emptyState={
          <EmptyState
            icon="security"
            title={t('admin.security.noThreats')}
            description={t('admin.security.noThreatsDescription')}
          />
        }
      />
    </div>
  );
};
```

---

## Settings Management

### General Settings

```typescript
// components/organisms/GeneralSettings.tsx
const GeneralSettings: React.FC = () => {
  const { t } = useTranslation();
  const { data: settings, isLoading } = useGetGeneralSettingsQuery();
  const [updateSettings, { isLoading: isUpdating }] = useUpdateGeneralSettingsMutation();
  
  const [localSettings, setLocalSettings] = useState<Partial<GeneralSettings>>({});

  useEffect(() => {
    if (settings) {
      setLocalSettings(settings);
    }
  }, [settings]);

  const handleSave = async () => {
    try {
      await updateSettings(localSettings).unwrap();
      toast.success(t('admin.settings.saved'));
    } catch (error) {
      toast.error(t('admin.settings.saveError'));
    }
  };

  return (
    <div className="general-settings">
      <Card>
        <CardHeader>
          <CardTitle>{t('admin.settings.general')}</CardTitle>
        </CardHeader>
        
        <CardContent>
          <div className="settings-form">
            <FormField
              label={t('admin.settings.siteName')}
              description={t('admin.settings.siteNameDescription')}
            >
              <Input
                value={localSettings.siteName || ''}
                onChange={(e) => setLocalSettings(prev => ({ ...prev, siteName: e.target.value }))}
                disabled={isLoading}
              />
            </FormField>

            <FormField
              label={t('admin.settings.siteDescription')}
              description={t('admin.settings.siteDescriptionDescription')}
            >
              <Textarea
                value={localSettings.siteDescription || ''}
                onChange={(e) => setLocalSettings(prev => ({ ...prev, siteDescription: e.target.value }))}
                disabled={isLoading}
                rows={3}
              />
            </FormField>

            <FormField
              label={t('admin.settings.maxUploadSize')}
              description={t('admin.settings.maxUploadSizeDescription')}
            >
              <Input
                type="number"
                value={localSettings.maxUploadSize || ''}
                onChange={(e) => setLocalSettings(prev => ({ ...prev, maxUploadSize: parseInt(e.target.value) }))}
                disabled={isLoading}
                suffix="MB"
              />
            </FormField>

            <FormField
              label={t('admin.settings.defaultLanguage')}
              description={t('admin.settings.defaultLanguageDescription')}
            >
              <Select
                value={localSettings.defaultLanguage || ''}
                onChange={(e) => setLocalSettings(prev => ({ ...prev, defaultLanguage: e.target.value }))}
                disabled={isLoading}
              >
                <option value="en">English</option>
                <option value="es">Español</option>
                <option value="fr">Français</option>
                <option value="de">Deutsch</option>
              </Select>
            </FormField>

            <FormField
              label={t('admin.settings.maintenanceMode')}
              description={t('admin.settings.maintenanceModeDescription')}
            >
              <Checkbox
                checked={localSettings.maintenanceMode || false}
                onChange={(checked) => setLocalSettings(prev => ({ ...prev, maintenanceMode: checked }))}
                disabled={isLoading}
              >
                {t('admin.settings.enableMaintenanceMode')}
              </Checkbox>
            </FormField>
          </div>
        </CardContent>

        <CardFooter>
          <Button
            variant="primary"
            onClick={handleSave}
            disabled={isLoading || isUpdating}
          >
            {isUpdating ? <Spinner size="sm" /> : t('common.save')}
          </Button>
        </CardFooter>
      </Card>
    </div>
  );
};
```

---

## Admin Permissions

### Permission Guard

```typescript
// components/organisms/AdminPermissionGuard.tsx
interface AdminPermissionGuardProps {
  permissions: string | string[];
  operator?: 'AND' | 'OR';
  fallback?: React.ReactNode;
  children: React.ReactNode;
}

const AdminPermissionGuard: React.FC<AdminPermissionGuardProps> = ({
  permissions,
  operator = 'AND',
  fallback = null,
  children,
}) => {
  const { user } = useAuth();

  const hasPermission = useMemo(() => {
    const requiredPermissions = Array.isArray(permissions)
      ? permissions
      : [permissions];

    if (!user?.permissions) {
      return false;
    }

    if (operator === 'OR') {
      return requiredPermissions.some(permission =>
        user.permissions.includes(permission)
      );
    }

    return requiredPermissions.every(permission =>
      user.permissions.includes(permission)
    );
  }, [permissions, operator, user?.permissions]);

  if (!hasPermission) {
    return <>{fallback}</>;
  }

  return <>{children}</>;
};

// Usage examples
<AdminPermissionGuard permissions="admin:users:read">
  <UserManagement />
</AdminPermissionGuard>

<AdminPermissionGuard 
  permissions={["admin:content:write", "admin:content:moderate"]} 
  operator="OR"
  fallback={<NoAccessMessage />}
>
  <ContentModeration />
</AdminPermissionGuard>
```

---

## Conclusion

The admin dashboard components provide a comprehensive interface for managing the DocVerse-AI platform. The implementation ensures:

1. **Comprehensive Management**: Tools for users, content, system monitoring, and security
2. **Data Visualization**: Rich analytics and metrics visualization
3. **Real-time Monitoring**: Live system health and security threat tracking
4. **Granular Permissions**: Role-based access control for admin features
5. **User-Friendly Interface**: Intuitive navigation and clear data presentation
6. **Scalability**: Components designed to handle large datasets efficiently

The dashboard architecture supports administrators in effectively managing all aspects of the platform, from user management to system security, with appropriate visualizations and tools for data-driven decision making.