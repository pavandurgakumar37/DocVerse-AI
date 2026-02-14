# DocVerse-AI Notification System Architecture

## Table of Contents
1. [Notification Architecture](#notification-architecture)
2. [Notification Types](#notification-types)
3. [Real-time Notifications](#real-time-notifications)
4. [Notification Components](#notification-components)
5. [Notification Center](#notification-center)
6. [Push Notifications](#push-notifications)
7. [Email Notifications](#email-notifications)
8. [Notification Preferences](#notification-preferences)

---

## Notification Architecture

### State Management

```typescript
// store/slices/notificationSlice.ts
interface NotificationState {
  items: Notification[];
  unreadCount: number;
  loading: boolean;
  error: string | null;
  pagination: PaginationState;
  filters: NotificationFilters;
  preferences: NotificationPreferences;
  realTimeConnected: boolean;
}

interface Notification {
  id: string;
  userId: string;
  type: NotificationType;
  title: string;
  message: string;
  data?: Record<string, any>;
  priority: 'low' | 'medium' | 'high' | 'urgent';
  status: 'unread' | 'read' | 'archived';
  category: 'system' | 'collaboration' | 'content' | 'security' | 'analytics';
  actionUrl?: string;
  actions?: NotificationAction[];
  createdAt: string;
  readAt?: string;
  expiresAt?: string;
  metadata: NotificationMetadata;
}

interface NotificationAction {
  id: string;
  label: string;
  url?: string;
  action?: string;
  style?: 'primary' | 'secondary' | 'danger';
}

interface NotificationMetadata {
  source: string;
  correlationId?: string;
  version: string;
  platform: 'web' | 'mobile' | 'email';
}

interface NotificationPreferences {
  enabled: boolean;
  categories: Record<string, {
    enabled: boolean;
    push: boolean;
    email: boolean;
    inApp: boolean;
  }>;
  quietHours: {
    enabled: boolean;
    startTime: string;
    endTime: string;
    timezone: string;
  };
  frequency: {
    digest: 'immediate' | 'hourly' | 'daily' | 'weekly';
    maxPerDay: number;
  };
}

type NotificationType = 
  | 'comment_reply'
  | 'content_mention'
  | 'bookmark_added'
  | 'rating_received'
  | 'content_shared'
  | 'content_updated'
  | 'system_maintenance'
  | 'security_alert'
  | 'usage_quota'
  | 'team_invitation'
  | 'ai_response_ready';
```

### RTK Query API

```typescript
// store/api/notificationApi.ts
export const notificationApi = createApi({
  reducerPath: 'notificationApi',
  baseQuery: fetchBaseQuery({
    baseUrl: '/api/v1/notifications',
    prepareHeaders: (headers, { getState }) => {
      const token = (getState() as RootState).auth.token;
      if (token) {
        headers.set('authorization', `Bearer ${token}`);
      }
      return headers;
    },
  }),
  tagTypes: ['Notification'],
  endpoints: (builder) => ({
    getNotifications: builder.query<Notification[], NotificationQueryParams>({
      query: (params) => ({
        url: '/',
        params,
      }),
      providesTags: ['Notification'],
    }),
    getNotification: builder.query<Notification, string>({
      query: (id) => `/${id}`,
      providesTags: (result, error, id) => [{ type: 'Notification', id }],
    }),
    markAsRead: builder.mutation<Notification, string>({
      query: (id) => ({
        url: `/${id}/read`,
        method: 'POST',
      }),
      invalidatesTags: (result, error, id) => [{ type: 'Notification', id }],
    }),
    markAllAsRead: builder.mutation<void, void>({
      query: () => ({
        url: '/read-all',
        method: 'POST',
      }),
      invalidatesTags: ['Notification'],
    }),
    archiveNotification: builder.mutation<Notification, string>({
      query: (id) => ({
        url: `/${id}/archive`,
        method: 'POST',
      }),
      invalidatesTags: (result, error, id) => [{ type: 'Notification', id }],
    }),
    deleteNotification: builder.mutation<void, string>({
      query: (id) => ({
        url: `/${id}`,
        method: 'DELETE',
      }),
      invalidatesTags: (result, error, id) => [{ type: 'Notification', id }],
    }),
    getUnreadCount: builder.query<{ count: number }, void>({
      query: () => '/unread-count',
      providesTags: ['Notification'],
    }),
    getPreferences: builder.query<NotificationPreferences, void>({
      query: () => '/preferences',
      providesTags: ['Notification'],
    }),
    updatePreferences: builder.mutation<NotificationPreferences, Partial<NotificationPreferences>>({
      query: (preferences) => ({
        url: '/preferences',
        method: 'PATCH',
        body: preferences,
      }),
      invalidatesTags: ['Notification'],
    }),
    subscribeToPush: builder.mutation<PushSubscription, PushSubscriptionData>({
      query: (subscription) => ({
        url: '/push/subscribe',
        method: 'POST',
        body: subscription,
      }),
    }),
  }),
});
```

---

## Notification Types

### Notification Type Definitions

```typescript
// types/notifications.ts
export const notificationTypes = {
  // Collaboration notifications
  comment_reply: {
    category: 'collaboration',
    priority: 'medium',
    icon: 'comment-reply',
    defaultActions: [
      { id: 'view', label: 'View Comment', style: 'primary' as const },
      { id: 'reply', label: 'Reply', style: 'secondary' as const },
    ],
  },
  content_mention: {
    category: 'collaboration',
    priority: 'medium',
    icon: 'mention',
    defaultActions: [
      { id: 'view', label: 'View Mention', style: 'primary' as const },
    ],
  },
  bookmark_added: {
    category: 'collaboration',
    priority: 'low',
    icon: 'bookmark',
    defaultActions: [
      { id: 'view', label: 'View Bookmark', style: 'primary' as const },
    ],
  },
  rating_received: {
    category: 'collaboration',
    priority: 'low',
    icon: 'star',
    defaultActions: [
      { id: 'view', label: 'View Rating', style: 'primary' as const },
    ],
  },
  content_shared: {
    category: 'collaboration',
    priority: 'medium',
    icon: 'share',
    defaultActions: [
      { id: 'view', label: 'View Shared Content', style: 'primary' as const },
    ],
  },

  // Content notifications
  content_updated: {
    category: 'content',
    priority: 'medium',
    icon: 'refresh',
    defaultActions: [
      { id: 'view', label: 'View Updates', style: 'primary' as const },
    ],
  },

  // System notifications
  system_maintenance: {
    category: 'system',
    priority: 'high',
    icon: 'maintenance',
    defaultActions: [
      { id: 'details', label: 'View Details', style: 'primary' as const },
    ],
  },
  security_alert: {
    category: 'security',
    priority: 'urgent',
    icon: 'security',
    defaultActions: [
      { id: 'secure', label: 'Secure Account', style: 'primary' as const },
      { id: 'dismiss', label: 'Dismiss', style: 'secondary' as const },
    ],
  },
  usage_quota: {
    category: 'analytics',
    priority: 'medium',
    icon: 'chart',
    defaultActions: [
      { id: 'upgrade', label: 'Upgrade Plan', style: 'primary' as const },
      { id: 'details', label: 'View Usage', style: 'secondary' as const },
    ],
  },
  team_invitation: {
    category: 'system',
    priority: 'high',
    icon: 'team',
    defaultActions: [
      { id: 'accept', label: 'Accept', style: 'primary' as const },
      { id: 'decline', label: 'Decline', style: 'secondary' as const },
    ],
  },
  ai_response_ready: {
    category: 'content',
    priority: 'medium',
    icon: 'ai',
    defaultActions: [
      { id: 'view', label: 'View Response', style: 'primary' as const },
    ],
  },
} as const;
```

### Notification Templates

```typescript
// utils/notificationTemplates.ts
export const notificationTemplates = {
  comment_reply: (data: CommentReplyData) => ({
    title: 'New Reply to Your Comment',
    message: `${data.authorName} replied: "${data.commentPreview}"`,
    actionUrl: `/documentation/${data.contentId}#comment-${data.commentId}`,
    data,
  }),
  content_mention: (data: MentionData) => ({
    title: 'You Were Mentioned',
    message: `${data.authorName} mentioned you in ${data.contentType}`,
    actionUrl: `/documentation/${data.contentId}#comment-${data.commentId}`,
    data,
  }),
  bookmark_added: (data: BookmarkData) => ({
    title: 'New Bookmark',
    message: `${data.userName} bookmarked "${data.contentTitle}"`,
    actionUrl: `/documentation/${data.contentId}`,
    data,
  }),
  rating_received: (data: RatingData) => ({
    title: 'New Rating',
    message: `${data.userName} rated your content ${data.rating} stars`,
    actionUrl: `/documentation/${data.contentId}`,
    data,
  }),
  content_shared: (data: ShareData) => ({
    title: 'Content Shared',
    message: `${data.userName} shared "${data.contentTitle}" with you`,
    actionUrl: data.shareUrl,
    data,
  }),
  content_updated: (data: ContentUpdateData) => ({
    title: 'Content Updated',
    message: `${data.contentTitle} has been updated`,
    actionUrl: `/documentation/${data.contentId}`,
    data,
  }),
  system_maintenance: (data: MaintenanceData) => ({
    title: 'Scheduled Maintenance',
    message: `System maintenance scheduled for ${data.startTime}`,
    actionUrl: '/maintenance',
    data,
  }),
  security_alert: (data: SecurityData) => ({
    title: 'Security Alert',
    message: data.message,
    actionUrl: '/security',
    data,
  }),
  usage_quota: (data: QuotaData) => ({
    title: 'Usage Quota Alert',
    message: `You've used ${data.percentage}% of your ${data.quotaType} quota`,
    actionUrl: '/usage',
    data,
  }),
  team_invitation: (data: InvitationData) => ({
    title: 'Team Invitation',
    message: `${data.inviterName} invited you to join ${data.teamName}`,
    actionUrl: `/invitations/${data.invitationId}`,
    data,
  }),
  ai_response_ready: (data: AIResponseData) => ({
    title: 'AI Response Ready',
    message: `Your AI-generated response for "${data.query}" is ready`,
    actionUrl: `/ai/responses/${data.responseId}`,
    data,
  }),
};
```

---

## Real-time Notifications

### WebSocket Integration

```typescript
// services/notificationWebSocket.ts
class NotificationWebSocket {
  private ws: WebSocket | null = null;
  private reconnectAttempts = 0;
  private maxReconnectAttempts = 5;
  private reconnectDelay = 1000;
  private isConnecting = false;
  private heartbeatInterval: number | null = null;

  constructor() {
    this.connect();
  }

  private connect() {
    if (this.isConnecting || this.ws?.readyState === WebSocket.OPEN) {
      return;
    }

    this.isConnecting = true;

    const token = tokenService.getAccessToken();
    const wsUrl = `${process.env.REACT_APP_WS_URL}/notifications?token=${token}`;

    this.ws = new WebSocket(wsUrl);

    this.ws.onopen = () => {
      console.log('Notification WebSocket connected');
      this.isConnecting = false;
      this.reconnectAttempts = 0;
      this.reconnectDelay = 1000;
      this.startHeartbeat();
    };

    this.ws.onmessage = (event) => {
      const message = JSON.parse(event.data);
      this.handleMessage(message);
    };

    this.ws.onclose = () => {
      console.log('Notification WebSocket disconnected');
      this.isConnecting = false;
      this.stopHeartbeat();
      this.attemptReconnect();
    };

    this.ws.onerror = (error) => {
      console.error('Notification WebSocket error:', error);
      this.isConnecting = false;
    };
  }

  private startHeartbeat() {
    this.heartbeatInterval = window.setInterval(() => {
      if (this.ws?.readyState === WebSocket.OPEN) {
        this.ws.send(JSON.stringify({ type: 'ping' }));
      }
    }, 30000); // 30 seconds
  }

  private stopHeartbeat() {
    if (this.heartbeatInterval) {
      clearInterval(this.heartbeatInterval);
      this.heartbeatInterval = null;
    }
  }

  private attemptReconnect() {
    if (this.reconnectAttempts >= this.maxReconnectAttempts) {
      console.error('Max reconnection attempts reached');
      return;
    }

    setTimeout(() => {
      this.reconnectAttempts++;
      this.reconnectDelay *= 2;
      this.connect();
    }, this.reconnectDelay);
  }

  private handleMessage(message: any) {
    switch (message.type) {
      case 'notification':
        this.handleNewNotification(message.data);
        break;
      case 'notification_read':
        this.handleNotificationRead(message.data);
        break;
      case 'unread_count':
        this.handleUnreadCountUpdate(message.data);
        break;
      case 'pong':
        // Heartbeat response
        break;
      default:
        console.warn('Unknown message type:', message.type);
    }
  }

  private handleNewNotification(notification: Notification) {
    // Dispatch to Redux store
    store.dispatch(notificationSlice.actions.addNotification(notification));
    
    // Show toast notification
    this.showToastNotification(notification);
    
    // Update badge count
    this.updateBadgeCount();
    
    // Play sound if enabled
    this.playNotificationSound(notification);
  }

  private handleNotificationRead(data: { notificationId: string }) {
    store.dispatch(
      notificationSlice.actions.markAsRead(data.notificationId)
    );
    this.updateBadgeCount();
  }

  private handleUnreadCountUpdate(data: { count: number }) {
    store.dispatch(
      notificationSlice.actions.setUnreadCount(data.count)
    );
    this.updateBadgeCount();
  }

  private showToastNotification(notification: Notification) {
    const { title, message, actions } = notification;
    
    toast.info(title, {
      description: message,
      action: actions?.map(action => ({
        label: action.label,
        onClick: () => this.handleNotificationAction(notification, action),
      })),
      duration: notification.priority === 'urgent' ? 0 : 5000,
    });
  }

  private handleNotificationAction(notification: Notification, action: NotificationAction) {
    if (action.url) {
      window.location.href = action.url;
    } else if (action.action) {
      // Handle custom action
      this.executeNotificationAction(action.action, notification);
    }
  }

  private executeNotificationAction(action: string, notification: Notification) {
    switch (action) {
      case 'accept_invitation':
        this.acceptTeamInvitation(notification.data.invitationId);
        break;
      case 'decline_invitation':
        this.declineTeamInvitation(notification.data.invitationId);
        break;
      case 'secure_account':
        window.location.href = '/security';
        break;
      default:
        console.warn('Unknown action:', action);
    }
  }

  private async acceptTeamInvitation(invitationId: string) {
    try {
      await store.dispatch(
        teamApi.endpoints.acceptInvitation.initiate(invitationId)
      ).unwrap();
      toast.success('Invitation accepted');
    } catch (error) {
      toast.error('Failed to accept invitation');
    }
  }

  private async declineTeamInvitation(invitationId: string) {
    try {
      await store.dispatch(
        teamApi.endpoints.declineInvitation.initiate(invitationId)
      ).unwrap();
      toast.success('Invitation declined');
    } catch (error) {
      toast.error('Failed to decline invitation');
    }
  }

  private updateBadgeCount() {
    const state = store.getState() as RootState;
    const unreadCount = state.notifications.unreadCount;
    
    // Update browser tab title
    if (unreadCount > 0) {
      document.title = `(${unreadCount}) DocVerse-AI`;
    } else {
      document.title = 'DocVerse-AI';
    }

    // Update favicon badge if supported
    if ('setAppBadge' in navigator) {
      navigator.setAppBadge(unreadCount);
    }
  }

  private playNotificationSound(notification: Notification) {
    // Play sound only for high/urgent priority notifications
    if (notification.priority === 'high' || notification.priority === 'urgent') {
      const audio = new Audio('/sounds/notification.mp3');
      audio.play().catch(() => {
        // Ignore errors (user might have disabled sound)
      });
    }
  }

  disconnect() {
    this.stopHeartbeat();
    if (this.ws) {
      this.ws.close();
      this.ws = null;
    }
  }
}

export const notificationWebSocket = new NotificationWebSocket();
```

---

## Notification Components

### Notification Toast

```typescript
// components/molecules/NotificationToast.tsx
interface NotificationToastProps {
  notification: Notification;
  onClose: () => void;
  onAction: (action: NotificationAction) => void;
}

const NotificationToast: React.FC<NotificationToastProps> = ({
  notification,
  onClose,
  onAction,
}) => {
  const { t } = useTranslation();

  const typeConfig = notificationTypes[notification.type];
  const IconComponent = Icons[typeConfig.icon];

  return (
    <div
      className={cn(
        'notification-toast',
        `notification-toast--${notification.priority}`,
        `notification-toast--${notification.category}`
      )}
    >
      <div className="notification-toast__content">
        <div className="notification-toast__icon">
          <IconComponent size="md" />
        </div>
        
        <div className="notification-toast__body">
          <div className="notification-toast__title">
            {notification.title}
          </div>
          
          <div className="notification-toast__message">
            {notification.message}
          </div>
          
          {notification.actions && (
            <div className="notification-toast__actions">
              {notification.actions.map((action) => (
                <Button
                  key={action.id}
                  variant={action.style === 'primary' ? 'primary' : 'ghost'}
                  size="sm"
                  onClick={() => onAction(action)}
                >
                  {action.label}
                </Button>
              ))}
            </div>
          )}
        </div>
      </div>
      
      <div className="notification-toast__close">
        <Button
          variant="ghost"
          size="sm"
          onClick={onClose}
          aria-label={t('common.close')}
        >
          <Icon name="close" size="sm" />
        </Button>
      </div>
    </div>
  );
};
```

### Notification Item

```typescript
// components/molecules/NotificationItem.tsx
interface NotificationItemProps {
  notification: Notification;
  onRead: (id: string) => void;
  onArchive: (id: string) => void;
  onDelete: (id: string) => void;
  onAction: (notification: Notification, action: NotificationAction) => void;
}

const NotificationItem: React.FC<NotificationItemProps> = ({
  notification,
  onRead,
  onArchive,
  onDelete,
  onAction,
}) => {
  const { t } = useTranslation();
  const [isExpanded, setIsExpanded] = useState(false);

  const typeConfig = notificationTypes[notification.type];
  const IconComponent = Icons[typeConfig.icon];

  const handleMarkAsRead = () => {
    if (notification.status === 'unread') {
      onRead(notification.id);
    }
  };

  const handleAction = (action: NotificationAction) => {
    onAction(notification, action);
    handleMarkAsRead();
  };

  return (
    <div
      className={cn(
        'notification-item',
        `notification-item--${notification.status}`,
        `notification-item--${notification.priority}`,
        `notification-item--${notification.category}`
      )}
      onClick={handleMarkAsRead}
    >
      <div className="notification-item__header">
        <div className="notification-item__icon">
          <IconComponent size="md" />
        </div>
        
        <div className="notification-item__content">
          <div className="notification-item__title">
            {notification.title}
            {notification.status === 'unread' && (
              <span className="notification-item__unread-indicator" />
            )}
          </div>
          
          <div className="notification-item__message">
            {notification.message}
          </div>
          
          <div className="notification-item__meta">
            <span className="notification-item__time">
              {formatRelativeTime(notification.createdAt)}
            </span>
            
            {notification.priority === 'urgent' && (
              <Badge variant="danger" size="sm">
                {t('notifications.urgent')}
              </Badge>
            )}
          </div>
        </div>
        
        <div className="notification-item__actions">
          <Dropdown
            trigger={
              <Button variant="ghost" size="sm">
                <Icon name="more-vertical" size="sm" />
              </Button>
            }
          >
            <DropdownItem onClick={() => setIsExpanded(!isExpanded)}>
              {isExpanded ? t('common.showLess') : t('common.showMore')}
            </DropdownItem>
            
            {notification.status === 'unread' && (
              <DropdownItem onClick={() => onRead(notification.id)}>
                {t('notifications.markAsRead')}
              </DropdownItem>
            )}
            
            <DropdownItem onClick={() => onArchive(notification.id)}>
              {t('notifications.archive')}
            </DropdownItem>
            
            <DropdownSeparator />
            
            <DropdownItem
              onClick={() => onDelete(notification.id)}
              variant="danger"
            >
              {t('common.delete')}
            </DropdownItem>
          </Dropdown>
        </div>
      </div>

      {isExpanded && (
        <div className="notification-item__details">
          {notification.data && (
            <div className="notification-item__data">
              <pre>{JSON.stringify(notification.data, null, 2)}</pre>
            </div>
          )}
          
          {notification.actions && (
            <div className="notification-item__action-buttons">
              {notification.actions.map((action) => (
                <Button
                  key={action.id}
                  variant={action.style === 'primary' ? 'primary' : 'ghost'}
                  size="sm"
                  onClick={() => handleAction(action)}
                >
                  {action.label}
                </Button>
              ))}
            </div>
          )}
        </div>
      )}
    </div>
  );
};
```

---

## Notification Center

### Notification Center Component

```typescript
// components/organisms/NotificationCenter.tsx
interface NotificationCenterProps {
  isOpen: boolean;
  onClose: () => void;
}

const NotificationCenter: React.FC<NotificationCenterProps> = ({
  isOpen,
  onClose,
}) => {
  const { t } = useTranslation();
  const dispatch = useAppDispatch();
  const {
    items: notifications,
    unreadCount,
    loading,
    filters,
  } = useAppSelector((state) => state.notifications);

  const [activeTab, setActiveTab] = useState<'all' | 'unread' | 'archived'>('all');
  const [selectedCategory, setSelectedCategory] = useState<string>('all');

  useEffect(() => {
    if (isOpen) {
      dispatch(
        notificationApi.endpoints.getNotifications.initiate({
          status: activeTab === 'all' ? undefined : activeTab,
          category: selectedCategory === 'all' ? undefined : selectedCategory,
        })
      );
    }
  }, [isOpen, activeTab, selectedCategory, dispatch]);

  const handleMarkAllAsRead = async () => {
    try {
      await dispatch(
        notificationApi.endpoints.markAllAsRead.initiate()
      ).unwrap();
    } catch (error) {
      toast.error(t('notifications.markAllReadError'));
    }
  };

  const handleNotificationRead = (id: string) => {
    dispatch(
      notificationApi.endpoints.markAsRead.initiate(id)
    );
  };

  const handleNotificationArchive = (id: string) => {
    dispatch(
      notificationApi.endpoints.archiveNotification.initiate(id)
    );
  };

  const handleNotificationDelete = (id: string) => {
    dispatch(
      notificationApi.endpoints.deleteNotification.initiate(id)
    );
  };

  const handleNotificationAction = (notification: Notification, action: NotificationAction) => {
    if (action.url) {
      window.location.href = action.url;
      onClose();
    } else if (action.action) {
      // Handle custom action
      console.log('Execute action:', action.action, notification);
    }
  };

  const filteredNotifications = notifications.filter((notification) => {
    if (activeTab === 'unread' && notification.status !== 'unread') {
      return false;
    }
    if (activeTab === 'archived' && notification.status !== 'archived') {
      return false;
    }
    if (selectedCategory !== 'all' && notification.category !== selectedCategory) {
      return false;
    }
    return true;
  });

  return (
    <Drawer
      open={isOpen}
      onClose={onClose}
      position="right"
      size="md"
      className="notification-center"
    >
      <DrawerHeader>
        <DrawerTitle>
          {t('notifications.notifications')}
          {unreadCount > 0 && (
            <Badge variant="primary" className="notification-center__badge">
              {unreadCount}
            </Badge>
          )}
        </DrawerTitle>
        
        <DrawerActions>
          {unreadCount > 0 && (
            <Button
              variant="ghost"
              size="sm"
              onClick={handleMarkAllAsRead}
            >
              {t('notifications.markAllAsRead')}
            </Button>
          )}
          
          <Button
            variant="ghost"
            size="sm"
            onClick={onClose}
          >
            <Icon name="close" size="sm" />
          </Button>
        </DrawerActions>
      </DrawerHeader>

      <div className="notification-center__tabs">
        <TabGroup
          value={activeTab}
          onChange={setActiveTab}
        >
          <Tab value="all">
            {t('notifications.all')}
          </Tab>
          <Tab value="unread">
            {t('notifications.unread')}
            {unreadCount > 0 && (
              <Badge variant="primary" size="sm">
                {unreadCount}
              </Badge>
            )}
          </Tab>
          <Tab value="archived">
            {t('notifications.archived')}
          </Tab>
        </TabGroup>
      </div>

      <div className="notification-center__filters">
        <Select
          value={selectedCategory}
          onChange={(e) => setSelectedCategory(e.target.value)}
          size="sm"
        >
          <option value="all">{t('notifications.allCategories')}</option>
          <option value="collaboration">{t('notifications.collaboration')}</option>
          <option value="content">{t('notifications.content')}</option>
          <option value="system">{t('notifications.system')}</option>
          <option value="security">{t('notifications.security')}</option>
          <option value="analytics">{t('notifications.analytics')}</option>
        </Select>
      </div>

      <div className="notification-center__content">
        {loading ? (
          <NotificationCenterSkeleton />
        ) : filteredNotifications.length === 0 ? (
          <EmptyState
            icon="notification"
            title={t('notifications.noNotifications')}
            description={t('notifications.noNotificationsDescription')}
          />
        ) : (
          <div className="notification-list">
            {filteredNotifications.map((notification) => (
              <NotificationItem
                key={notification.id}
                notification={notification}
                onRead={handleNotificationRead}
                onArchive={handleNotificationArchive}
                onDelete={handleNotificationDelete}
                onAction={handleNotificationAction}
              />
            ))}
          </div>
        )}
      </div>

      <DrawerFooter>
        <Button
          variant="ghost"
          onClick={() => window.location.href = '/notifications/settings'}
        >
          {t('notifications.settings')}
        </Button>
      </DrawerFooter>
    </Drawer>
  );
};
```

### Notification Bell

```typescript
// components/molecules/NotificationBell.tsx
interface NotificationBellProps {
  className?: string;
}

const NotificationBell: React.FC<NotificationBellProps> = ({ className }) => {
  const { t } = useTranslation();
  const [isOpen, setIsOpen] = useState(false);
  const unreadCount = useAppSelector((state) => state.notifications.unreadCount);

  const handleToggle = () => {
    setIsOpen(!isOpen);
  };

  return (
    <>
      <Button
        variant="ghost"
        className={cn('notification-bell', className)}
        onClick={handleToggle}
        aria-label={t('notifications.notifications')}
      >
        <Icon name="bell" size="md" />
        {unreadCount > 0 && (
          <Badge
            variant="danger"
            size="sm"
            className="notification-bell__badge"
          >
            {unreadCount > 99 ? '99+' : unreadCount}
          </Badge>
        )}
      </Button>

      <NotificationCenter
        isOpen={isOpen}
        onClose={() => setIsOpen(false)}
      />
    </>
  );
};
```

---

## Push Notifications

### Push Notification Service

```typescript
// services/pushNotificationService.ts
class PushNotificationService {
  private subscription: PushSubscription | null = null;
  private isSupported = 'serviceWorker' in navigator && 'PushManager' in window;

  async requestPermission(): Promise<NotificationPermission> {
    if (!this.isSupported) {
      throw new Error('Push notifications are not supported');
    }

    const permission = await Notification.requestPermission();
    return permission;
  }

  async subscribe(): Promise<PushSubscription | null> {
    if (!this.isSupported) {
      throw new Error('Push notifications are not supported');
    }

    try {
      // Register service worker
      const registration = await navigator.serviceWorker.register('/sw.js');
      
      // Subscribe to push notifications
      const subscription = await registration.pushManager.subscribe({
        userVisibleOnly: true,
        applicationServerKey: this.urlBase64ToUint8Array(
          process.env.REACT_APP_VAPID_PUBLIC_KEY!
        ),
      });

      this.subscription = subscription;

      // Send subscription to server
      await this.sendSubscriptionToServer(subscription);

      return subscription;
    } catch (error) {
      console.error('Failed to subscribe to push notifications:', error);
      return null;
    }
  }

  async unsubscribe(): Promise<void> {
    if (!this.subscription) {
      return;
    }

    try {
      await this.subscription.unsubscribe();
      this.subscription = null;

      // Remove subscription from server
      await this.removeSubscriptionFromServer();
    } catch (error) {
      console.error('Failed to unsubscribe from push notifications:', error);
    }
  }

  private async sendSubscriptionToServer(subscription: PushSubscription): Promise<void> {
    const subscriptionData = {
      endpoint: subscription.endpoint,
      keys: {
        p256dh: subscription.getKey('p256dh'),
        auth: subscription.getKey('auth'),
      },
    };

    await store.dispatch(
      notificationApi.endpoints.subscribeToPush.initiate(subscriptionData)
    ).unwrap();
  }

  private async removeSubscriptionFromServer(): Promise<void> {
    // Implementation depends on your API
    console.log('Remove subscription from server');
  }

  private urlBase64ToUint8Array(base64String: string): Uint8Array {
    const padding = '='.repeat((4 - (base64String.length % 4)) % 4);
    const base64 = (base64String + padding)
      .replace(/-/g, '+')
      .replace(/_/g, '/');

    const rawData = window.atob(base64);
    const outputArray = new Uint8Array(rawData.length);

    for (let i = 0; i < rawData.length; ++i) {
      outputArray[i] = rawData.charCodeAt(i);
    }

    return outputArray;
  }

  isPermissionGranted(): boolean {
    return Notification.permission === 'granted';
  }

  isPermissionDenied(): boolean {
    return Notification.permission === 'denied';
  }
}

export const pushNotificationService = new PushNotificationService();
```

### Service Worker

```typescript
// public/sw.js
self.addEventListener('push', (event) => {
  const options = {
    body: event.data?.text() || 'New notification',
    icon: '/icons/icon-192x192.png',
    badge: '/icons/badge-72x72.png',
    vibrate: [100, 50, 100],
    data: {
      dateOfArrival: Date.now(),
      primaryKey: 1,
    },
    actions: [
      {
        action: 'explore',
        title: 'Explore this new world',
        icon: '/images/checkmark.png',
      },
      {
        action: 'close',
        title: 'Close notification',
        icon: '/images/xmark.png',
      },
    ],
  };

  event.waitUntil(
    self.registration.showNotification('Push notification', options)
  );
});

self.addEventListener('notificationclick', (event) => {
  event.notification.close();

  if (event.action === 'explore') {
    event.waitUntil(
      clients.openWindow('/notifications')
    );
  } else if (event.action === 'close') {
    // Just close the notification
  } else {
    // Default action - open the app
    event.waitUntil(
      clients.openWindow('/')
    );
  }
});

self.addEventListener('notificationclose', (event) => {
  // Handle notification close
  console.log('Notification closed', event);
});
```

---

## Email Notifications

### Email Notification Service

```typescript
// services/emailNotificationService.ts
class EmailNotificationService {
  async sendEmailNotification(
    userId: string,
    type: NotificationType,
    data: any
  ): Promise<void> {
    try {
      await apiClient.post('/notifications/email', {
        userId,
        type,
        data,
      });
    } catch (error) {
      console.error('Failed to send email notification:', error);
    }
  }

  async sendDigestEmail(
    userId: string,
    frequency: 'daily' | 'weekly'
  ): Promise<void> {
    try {
      await apiClient.post('/notifications/email/digest', {
        userId,
        frequency,
      });
    } catch (error) {
      console.error('Failed to send digest email:', error);
    }
  }

  async unsubscribeEmail(
    userId: string,
    token: string
  ): Promise<void> {
    try {
      await apiClient.post('/notifications/email/unsubscribe', {
        userId,
        token,
      });
    } catch (error) {
      console.error('Failed to unsubscribe from email notifications:', error);
    }
  }
}

export const emailNotificationService = new EmailNotificationService();
```

---

## Notification Preferences

### Notification Settings Page

```typescript
// components/pages/NotificationSettingsPage.tsx
const NotificationSettingsPage: React.FC = () => {
  const { t } = useTranslation();
  const dispatch = useAppDispatch();
  const { preferences } = useAppSelector((state) => state.notifications);
  
  const [localPreferences, setLocalPreferences] = useState(preferences);
  const [isSaving, setIsSaving] = useState(false);

  useEffect(() => {
    dispatch(notificationApi.endpoints.getPreferences.initiate());
  }, [dispatch]);

  const handleSave = async () => {
    try {
      setIsSaving(true);
      await dispatch(
        notificationApi.endpoints.updatePreferences.initiate(localPreferences)
      ).unwrap();
      toast.success(t('notifications.settingsSaved'));
    } catch (error) {
      toast.error(t('notifications.settingsSaveError'));
    } finally {
      setIsSaving(false);
    }
  };

  const handleCategoryToggle = (category: string, field: keyof NotificationPreferences['categories'][string]) => {
    setLocalPreferences((prev) => ({
      ...prev,
      categories: {
        ...prev.categories,
        [category]: {
          ...prev.categories[category],
          [field]: !prev.categories[category][field],
        },
      },
    }));
  };

  const handleQuietHoursToggle = (enabled: boolean) => {
    setLocalPreferences((prev) => ({
      ...prev,
      quietHours: {
        ...prev.quietHours,
        enabled,
      },
    }));
  };

  const handleQuietHoursTimeChange = (field: 'startTime' | 'endTime', value: string) => {
    setLocalPreferences((prev) => ({
      ...prev,
      quietHours: {
        ...prev.quietHours,
        [field]: value,
      },
    }));
  };

  const handleFrequencyChange = (frequency: NotificationPreferences['frequency']['digest']) => {
    setLocalPreferences((prev) => ({
      ...prev,
      frequency: {
        ...prev.frequency,
        digest: frequency,
      },
    }));
  };

  return (
    <div className="notification-settings-page">
      <PageHeader
        title={t('notifications.settings')}
        subtitle={t('notifications.settingsDescription')}
      />

      <div className="notification-settings-content">
        <Card className="notification-settings-card">
          <CardHeader>
            <CardTitle>{t('notifications.generalSettings')}</CardTitle>
          </CardHeader>
          
          <CardContent>
            <FormField>
              <Checkbox
                checked={localPreferences.enabled}
                onChange={(checked) =>
                  setLocalPreferences((prev) => ({ ...prev, enabled: checked }))
                }
              >
                {t('notifications.enableNotifications')}
              </Checkbox>
            </FormField>

            <FormField label={t('notifications.digestFrequency')}>
              <Select
                value={localPreferences.frequency.digest}
                onChange={(e) => handleFrequencyChange(e.target.value as any)}
              >
                <option value="immediate">{t('notifications.immediate')}</option>
                <option value="hourly">{t('notifications.hourly')}</option>
                <option value="daily">{t('notifications.daily')}</option>
                <option value="weekly">{t('notifications.weekly')}</option>
              </Select>
            </FormField>
          </CardContent>
        </Card>

        <Card className="notification-settings-card">
          <CardHeader>
            <CardTitle>{t('notifications.categorySettings')}</CardTitle>
          </CardHeader>
          
          <CardContent>
            <div className="notification-categories">
              {Object.entries(localPreferences.categories).map(([category, settings]) => (
                <div key={category} className="notification-category">
                  <div className="notification-category__header">
                    <h4>{t(`notifications.categories.${category}`)}</h4>
                    <Checkbox
                      checked={settings.enabled}
                      onChange={(checked) =>
                        handleCategoryToggle(category, 'enabled')
                      }
                    >
                      {t('notifications.enabled')}
                    </Checkbox>
                  </div>
                  
                  <div className="notification-category__channels">
                    <Checkbox
                      checked={settings.inApp}
                      onChange={(checked) =>
                        handleCategoryToggle(category, 'inApp')
                      }
                      disabled={!settings.enabled}
                    >
                      {t('notifications.inApp')}
                    </Checkbox>
                    
                    <Checkbox
                      checked={settings.push}
                      onChange={(checked) =>
                        handleCategoryToggle(category, 'push')
                      }
                      disabled={!settings.enabled}
                    >
                      {t('notifications.push')}
                    </Checkbox>
                    
                    <Checkbox
                      checked={settings.email}
                      onChange={(checked) =>
                        handleCategoryToggle(category, 'email')
                      }
                      disabled={!settings.enabled}
                    >
                      {t('notifications.email')}
                    </Checkbox>
                  </div>
                </div>
              ))}
            </div>
          </CardContent>
        </Card>

        <Card className="notification-settings-card">
          <CardHeader>
            <CardTitle>{t('notifications.quietHours')}</CardTitle>
          </CardHeader>
          
          <CardContent>
            <FormField>
              <Checkbox
                checked={localPreferences.quietHours.enabled}
                onChange={handleQuietHoursToggle}
              >
                {t('notifications.enableQuietHours')}
              </Checkbox>
            </FormField>

            {localPreferences.quietHours.enabled && (
              <div className="quiet-hours-settings">
                <FormField label={t('notifications.startTime')}>
                  <Input
                    type="time"
                    value={localPreferences.quietHours.startTime}
                    onChange={(e) =>
                      handleQuietHoursTimeChange('startTime', e.target.value)
                    }
                  />
                </FormField>

                <FormField label={t('notifications.endTime')}>
                  <Input
                    type="time"
                    value={localPreferences.quietHours.endTime}
                    onChange={(e) =>
                      handleQuietHoursTimeChange('endTime', e.target.value)
                    }
                  />
                </FormField>

                <FormField label={t('notifications.timezone')}>
                  <Select
                    value={localPreferences.quietHours.timezone}
                    onChange={(e) =>
                      setLocalPreferences((prev) => ({
                        ...prev,
                        quietHours: {
                          ...prev.quietHours,
                          timezone: e.target.value,
                        },
                      }))
                    }
                  >
                    {getTimezones().map((timezone) => (
                      <option key={timezone.value} value={timezone.value}>
                        {timezone.label}
                      </option>
                    ))}
                  </Select>
                </FormField>
              </div>
            )}
          </CardContent>
        </Card>

        <div className="notification-settings-actions">
          <Button
            variant="primary"
            onClick={handleSave}
            disabled={isSaving}
          >
            {isSaving ? <Spinner size="sm" /> : t('common.save')}
          </Button>
        </div>
      </div>
    </div>
  );
};
```

---

## Conclusion

The notification system architecture provides a comprehensive solution for managing user notifications across the DocVerse-AI platform. The implementation ensures:

1. **Real-time Delivery**: WebSocket integration for instant notification delivery
2. **Multi-channel Support**: In-app, push, and email notifications
3. **User Control**: Granular notification preferences and settings
4. **Accessibility**: WCAG-compliant notification components
5. **Performance**: Efficient state management and rendering
6. **Scalability**: Architecture designed to handle millions of notifications

The system supports various notification types, from collaboration updates to security alerts, with appropriate priority levels and actions. The real-time nature of the notifications enhances user engagement and keeps users informed of relevant activities within the platform.