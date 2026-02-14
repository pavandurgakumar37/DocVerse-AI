# DocVerse-AI Collaboration Components

## Table of Contents
1. [Collaboration Architecture](#collaboration-architecture)
2. [Bookmark System](#bookmark-system)
3. [Rating System](#rating-system)
4. [Comment System](#comment-system)
5. [Real-time Collaboration](#real-time-collaboration)
6. [Activity Feed](#activity-feed)
7. [Sharing Features](#sharing-features)
8. [Integration with Search](#integration-with-search)

---

## Collaboration Architecture

### State Management

```typescript
// store/slices/collaborationSlice.ts
interface CollaborationState {
  bookmarks: {
    items: Bookmark[];
    loading: boolean;
    error: string | null;
    pagination: PaginationState;
  };
  ratings: {
    items: Rating[];
    userRatings: Record<string, number>;
    loading: boolean;
    error: string | null;
  };
  comments: {
    items: Comment[];
    replies: Record<string, Comment[]>;
    loading: boolean;
    error: string | null;
    pagination: PaginationState;
  };
  sharing: {
    sharedItems: SharedItem[];
    loading: boolean;
    error: string | null;
  };
  activity: {
    items: ActivityItem[];
    loading: boolean;
    error: string | null;
    unreadCount: number;
  };
}

interface Bookmark {
  id: string;
  userId: string;
  contentId: string;
  title: string;
  description?: string;
  tags: string[];
  category: string;
  isPrivate: boolean;
  createdAt: string;
  updatedAt: string;
  content?: ContentItem;
}

interface Rating {
  id: string;
  userId: string;
  contentId: string;
  rating: number; // 1-5
  review?: string;
  createdAt: string;
  updatedAt: string;
  user?: User;
}

interface Comment {
  id: string;
  userId: string;
  contentId: string;
  parentId?: string;
  content: string;
  mentions: string[];
  attachments: Attachment[];
  reactions: Reaction[];
  createdAt: string;
  updatedAt: string;
  isEdited: boolean;
  user?: User;
  replies?: Comment[];
}

interface SharedItem {
  id: string;
  userId: string;
  contentId: string;
  shareType: 'public' | 'private' | 'team';
  permissions: SharePermission[];
  expiresAt?: string;
  createdAt: string;
  shareUrl: string;
}
```

### RTK Query API

```typescript
// store/api/collaborationApi.ts
export const collaborationApi = createApi({
  reducerPath: 'collaborationApi',
  baseQuery: fetchBaseQuery({
    baseUrl: '/api/v1/collaboration',
    prepareHeaders: (headers, { getState }) => {
      const token = (getState() as RootState).auth.token;
      if (token) {
        headers.set('authorization', `Bearer ${token}`);
      }
      return headers;
    },
  }),
  tagTypes: ['Bookmark', 'Rating', 'Comment', 'Share'],
  endpoints: (builder) => ({
    // Bookmarks
    getBookmarks: builder.query<Bookmark[], BookmarkQueryParams>({
      query: (params) => ({
        url: '/bookmarks',
        params,
      }),
      providesTags: ['Bookmark'],
    }),
    createBookmark: builder.mutation<Bookmark, CreateBookmarkRequest>({
      query: (bookmark) => ({
        url: '/bookmarks',
        method: 'POST',
        body: bookmark,
      }),
      invalidatesTags: ['Bookmark'],
    }),
    updateBookmark: builder.mutation<Bookmark, UpdateBookmarkRequest>({
      query: ({ id, ...patch }) => ({
        url: `/bookmarks/${id}`,
        method: 'PATCH',
        body: patch,
      }),
      invalidatesTags: ['Bookmark'],
    }),
    deleteBookmark: builder.mutation<void, string>({
      query: (id) => ({
        url: `/bookmarks/${id}`,
        method: 'DELETE',
      }),
      invalidatesTags: ['Bookmark'],
    }),

    // Ratings
    getRatings: builder.query<Rating[], RatingQueryParams>({
      query: (params) => ({
        url: '/ratings',
        params,
      }),
      providesTags: ['Rating'],
    }),
    createRating: builder.mutation<Rating, CreateRatingRequest>({
      query: (rating) => ({
        url: '/ratings',
        method: 'POST',
        body: rating,
      }),
      invalidatesTags: ['Rating'],
    }),
    updateRating: builder.mutation<Rating, UpdateRatingRequest>({
      query: ({ id, ...patch }) => ({
        url: `/ratings/${id}`,
        method: 'PATCH',
        body: patch,
      }),
      invalidatesTags: ['Rating'],
    }),

    // Comments
    getComments: builder.query<Comment[], CommentQueryParams>({
      query: (params) => ({
        url: '/comments',
        params,
      }),
      providesTags: ['Comment'],
    }),
    createComment: builder.mutation<Comment, CreateCommentRequest>({
      query: (comment) => ({
        url: '/comments',
        method: 'POST',
        body: comment,
      }),
      invalidatesTags: ['Comment'],
    }),
    updateComment: builder.mutation<Comment, UpdateCommentRequest>({
      query: ({ id, ...patch }) => ({
        url: `/comments/${id}`,
        method: 'PATCH',
        body: patch,
      }),
      invalidatesTags: ['Comment'],
    }),
    deleteComment: builder.mutation<void, string>({
      query: (id) => ({
        url: `/comments/${id}`,
        method: 'DELETE',
      }),
      invalidatesTags: ['Comment'],
    }),

    // Sharing
    shareContent: builder.mutation<SharedItem, ShareContentRequest>({
      query: (share) => ({
        url: '/share',
        method: 'POST',
        body: share,
      }),
      invalidatesTags: ['Share'],
    }),
    getSharedItems: builder.query<SharedItem[], ShareQueryParams>({
      query: (params) => ({
        url: '/share',
        params,
      }),
      providesTags: ['Share'],
    }),
  }),
});
```

---

## Bookmark System

### Bookmark Button Component

```typescript
// components/molecules/BookmarkButton.tsx
interface BookmarkButtonProps {
  contentId: string;
  contentType: string;
  title: string;
  description?: string;
  variant?: 'icon' | 'button' | 'toggle';
  size?: 'sm' | 'md' | 'lg';
  showCount?: boolean;
  className?: string;
}

const BookmarkButton: React.FC<BookmarkButtonProps> = ({
  contentId,
  contentType,
  title,
  description,
  variant = 'icon',
  size = 'md',
  showCount = false,
  className,
}) => {
  const { t } = useTranslation();
  const dispatch = useAppDispatch();
  const [isBookmarked, setIsBookmarked] = useState(false);
  const [bookmarkCount, setBookmarkCount] = useState(0);
  const [isLoading, setIsLoading] = useState(false);
  const [showDialog, setShowDialog] = useState(false);

  // Get bookmark status from store
  const bookmark = useAppSelector((state) =>
    state.collaboration.bookmarks.items.find(
      (b) => b.contentId === contentId
    )
  );

  useEffect(() => {
    setIsBookmarked(!!bookmark);
  }, [bookmark]);

  const handleBookmark = async (e: React.MouseEvent) => {
    e.preventDefault();
    e.stopPropagation();

    if (isBookmarked) {
      await handleRemoveBookmark();
    } else {
      if (variant === 'toggle') {
        // Quick bookmark without dialog
        await handleQuickBookmark();
      } else {
        setShowDialog(true);
      }
    }
  };

  const handleQuickBookmark = async () => {
    try {
      setIsLoading(true);
      await dispatch(
        collaborationApi.endpoints.createBookmark.initiate({
          contentId,
          contentType,
          title,
          description,
          tags: [],
          category: 'general',
          isPrivate: false,
        })
      ).unwrap();
      
      setIsBookmarked(true);
      setBookmarkCount(prev => prev + 1);
      
      // Show success toast
      toast.success(t('collaboration.bookmarkAdded'));
    } catch (error) {
      toast.error(t('collaboration.bookmarkError'));
    } finally {
      setIsLoading(false);
    }
  };

  const handleRemoveBookmark = async () => {
    if (!bookmark) return;

    try {
      setIsLoading(true);
      await dispatch(
        collaborationApi.endpoints.deleteBookmark.initiate(bookmark.id)
      ).unwrap();
      
      setIsBookmarked(false);
      setBookmarkCount(prev => Math.max(0, prev - 1));
      
      toast.success(t('collaboration.bookmarkRemoved'));
    } catch (error) {
      toast.error(t('collaboration.bookmarkRemoveError'));
    } finally {
      setIsLoading(false);
    }
  };

  const renderButton = () => {
    const baseProps = {
      onClick: handleBookmark,
      disabled: isLoading,
      className: cn(
        'bookmark-button',
        isBookmarked && 'bookmark-button--active',
        `bookmark-button--${variant}`,
        `bookmark-button--${size}`,
        className
      ),
    };

    switch (variant) {
      case 'icon':
        return (
          <button {...baseProps} aria-label={t('collaboration.bookmark')}>
            <Icon
              name={isBookmarked ? 'bookmark-filled' : 'bookmark'}
              size={size === 'sm' ? 'sm' : size === 'lg' ? 'lg' : 'md'}
            />
          </button>
        );

      case 'button':
        return (
          <Button {...baseProps} variant="ghost" size={size}>
            <Icon
              name={isBookmarked ? 'bookmark-filled' : 'bookmark'}
              className="mr-2"
            />
            {isBookmarked ? t('collaboration.bookmarked') : t('collaboration.bookmark')}
          </Button>
        );

      case 'toggle':
        return (
          <ToggleButton
            {...baseProps}
            pressed={isBookmarked}
            size={size}
          >
            <Icon
              name={isBookmarked ? 'bookmark-filled' : 'bookmark'}
              className="mr-2"
            />
            {isBookmarked ? t('collaboration.bookmarked') : t('collaboration.bookmark')}
          </ToggleButton>
        );

      default:
        return null;
    }
  };

  return (
    <>
      {renderButton()}
      
      {showCount && (
        <span className="bookmark-count">
          {bookmarkCount}
        </span>
      )}

      <BookmarkDialog
        open={showDialog}
        onClose={() => setShowDialog(false)}
        contentId={contentId}
        contentType={contentType}
        title={title}
        description={description}
        onSave={(bookmarkData) => {
          dispatch(
            collaborationApi.endpoints.createBookmark.initiate(bookmarkData)
          );
          setIsBookmarked(true);
          setShowDialog(false);
        }}
      />
    </>
  );
};
```

### Bookmark Dialog

```typescript
// components/organisms/BookmarkDialog.tsx
interface BookmarkDialogProps {
  open: boolean;
  onClose: () => void;
  contentId: string;
  contentType: string;
  title: string;
  description?: string;
  onSave: (bookmark: CreateBookmarkRequest) => void;
}

const BookmarkDialog: React.FC<BookmarkDialogProps> = ({
  open,
  onClose,
  contentId,
  contentType,
  title,
  description,
  onSave,
}) => {
  const { t } = useTranslation();
  const [categories, setCategories] = useState<BookmarkCategory[]>([]);
  const [isLoading, setIsLoading] = useState(false);

  const {
    register,
    handleSubmit,
    formState: { errors },
    reset,
    setValue,
    watch,
  } = useForm<CreateBookmarkRequest>({
    defaultValues: {
      contentId,
      contentType,
      title,
      description,
      tags: [],
      category: 'general',
      isPrivate: false,
    },
  });

  const selectedTags = watch('tags');
  const selectedCategory = watch('category');

  useEffect(() => {
    if (open) {
      // Load categories
      fetchBookmarkCategories().then(setCategories);
      reset({
        contentId,
        contentType,
        title,
        description,
        tags: [],
        category: 'general',
        isPrivate: false,
      });
    }
  }, [open, contentId, contentType, title, description, reset]);

  const handleAddTag = (tag: string) => {
    if (tag && !selectedTags.includes(tag)) {
      setValue('tags', [...selectedTags, tag]);
    }
  };

  const handleRemoveTag = (tagToRemove: string) => {
    setValue(
      'tags',
      selectedTags.filter((tag) => tag !== tagToRemove)
    );
  };

  const onSubmit = async (data: CreateBookmarkRequest) => {
    try {
      setIsLoading(true);
      await onSave(data);
      onClose();
    } catch (error) {
      console.error('Failed to save bookmark:', error);
    } finally {
      setIsLoading(false);
    }
  };

  return (
    <Dialog open={open} onClose={onClose} size="md">
      <DialogHeader>
        <DialogTitle>{t('collaboration.addBookmark')}</DialogTitle>
        <DialogDescription>
          {t('collaboration.addBookmarkDescription')}
        </DialogDescription>
      </DialogHeader>

      <form onSubmit={handleSubmit(onSubmit)} className="bookmark-form">
        <FormField
          label={t('collaboration.bookmarkTitle')}
          error={errors.title?.message}
        >
          <Input
            {...register('title', { required: true })}
            placeholder={t('collaboration.bookmarkTitlePlaceholder')}
          />
        </FormField>

        <FormField
          label={t('collaboration.bookmarkDescription')}
          error={errors.description?.message}
        >
          <Textarea
            {...register('description')}
            placeholder={t('collaboration.bookmarkDescriptionPlaceholder')}
            rows={3}
          />
        </FormField>

        <FormField
          label={t('collaboration.category')}
          error={errors.category?.message}
        >
          <Select {...register('category', { required: true })}>
            {categories.map((category) => (
              <option key={category.id} value={category.id}>
                {category.name}
              </option>
            ))}
          </Select>
        </FormField>

        <FormField label={t('collaboration.tags')}>
          <TagInput
            value={selectedTags}
            onChange={(tags) => setValue('tags', tags)}
            placeholder={t('collaboration.addTags')}
            suggestions={getPopularTags()}
          />
        </FormField>

        <FormField>
          <Checkbox {...register('isPrivate')}>
            {t('collaboration.privateBookmark')}
          </Checkbox>
        </FormField>

        <DialogFooter>
          <Button
            type="button"
            variant="ghost"
            onClick={onClose}
            disabled={isLoading}
          >
            {t('common.cancel')}
          </Button>
          <Button
            type="submit"
            variant="primary"
            disabled={isLoading}
          >
            {isLoading ? <Spinner size="sm" /> : t('collaboration.saveBookmark')}
          </Button>
        </DialogFooter>
      </form>
    </Dialog>
  );
};
```

### Bookmarks Page

```typescript
// components/pages/BookmarksPage.tsx
const BookmarksPage: React.FC = () => {
  const { t } = useTranslation();
  const dispatch = useAppDispatch();
  const { items: bookmarks, loading, error } = useAppSelector(
    (state) => state.collaboration.bookmarks
  );

  const [filters, setFilters] = useState<BookmarkFilters>({
    category: 'all',
    tags: [],
    search: '',
    sortBy: 'createdAt',
    sortOrder: 'desc',
  });

  const [pagination, setPagination] = useState({
    page: 1,
    pageSize: 20,
  });

  useEffect(() => {
    dispatch(
      collaborationApi.endpoints.getBookmarks.initiate({
        ...filters,
        ...pagination,
      })
    );
  }, [dispatch, filters, pagination]);

  const handleFilterChange = (newFilters: Partial<BookmarkFilters>) => {
    setFilters((prev) => ({ ...prev, ...newFilters }));
    setPagination((prev) => ({ ...prev, page: 1 }));
  };

  const handleBookmarkUpdate = (bookmarkId: string, updates: Partial<Bookmark>) => {
    dispatch(
      collaborationApi.endpoints.updateBookmark.initiate({
        id: bookmarkId,
        ...updates,
      })
    );
  };

  const handleBookmarkDelete = (bookmarkId: string) => {
    dispatch(
      collaborationApi.endpoints.deleteBookmark.initiate(bookmarkId)
    );
  };

  if (loading) {
    return <BookmarksSkeleton />;
  }

  if (error) {
    return <ErrorMessage error={error} />;
  }

  return (
    <div className="bookmarks-page">
      <PageHeader
        title={t('collaboration.myBookmarks')}
        subtitle={t('collaboration.myBookmarksDescription')}
      />

      <div className="bookmarks-content">
        <div className="bookmarks-sidebar">
          <BookmarkFilters
            filters={filters}
            onChange={handleFilterChange}
          />
        </div>

        <div className="bookmarks-main">
          <div className="bookmarks-header">
            <BookmarkSort
              sortBy={filters.sortBy}
              sortOrder={filters.sortOrder}
              onChange={(sortBy, sortOrder) =>
                handleFilterChange({ sortBy, sortOrder })
              }
            />
            
            <BookmarkViewToggle />
          </div>

          <div className="bookmarks-list">
            {bookmarks.length === 0 ? (
              <EmptyState
                icon="bookmark"
                title={t('collaboration.noBookmarks')}
                description={t('collaboration.noBookmarksDescription')}
              />
            ) : (
              bookmarks.map((bookmark) => (
                <BookmarkCard
                  key={bookmark.id}
                  bookmark={bookmark}
                  onUpdate={(updates) =>
                    handleBookmarkUpdate(bookmark.id, updates)
                  }
                  onDelete={() => handleBookmarkDelete(bookmark.id)}
                />
              ))
            )}
          </div>

          {bookmarks.length > 0 && (
            <Pagination
              currentPage={pagination.page}
              pageSize={pagination.pageSize}
              totalItems={bookmarks.length}
              onPageChange={(page) =>
                setPagination((prev) => ({ ...prev, page }))
              }
            />
          )}
        </div>
      </div>
    </div>
  );
};
```

---

## Rating System

### Rating Component

```typescript
// components/molecules/RatingComponent.tsx
interface RatingComponentProps {
  contentId: string;
  value?: number;
  count?: number;
  readonly?: boolean;
  size?: 'sm' | 'md' | 'lg';
  showCount?: boolean;
  allowReview?: boolean;
  onRate?: (rating: number, review?: string) => void;
  className?: string;
}

const RatingComponent: React.FC<RatingComponentProps> = ({
  contentId,
  value = 0,
  count = 0,
  readonly = false,
  size = 'md',
  showCount = true,
  allowReview = false,
  onRate,
  className,
}) => {
  const { t } = useTranslation();
  const [hoveredStar, setHoveredStar] = useState(0);
  const [isDialogOpen, setIsDialogOpen] = useState(false);
  const [pendingRating, setPendingRating] = useState(0);

  const handleStarClick = (rating: number) => {
    if (readonly) return;

    if (allowReview) {
      setPendingRating(rating);
      setIsDialogOpen(true);
    } else {
      onRate?.(rating);
    }
  };

  const handleStarHover = (rating: number) => {
    if (readonly) return;
    setHoveredStar(rating);
  };

  const handleStarLeave = () => {
    setHoveredStar(0);
  };

  const renderStars = () => {
    const stars = [];
    const displayValue = hoveredStar || value;

    for (let i = 1; i <= 5; i++) {
      const isFilled = i <= displayValue;
      const isHalfFilled = i === Math.ceil(displayValue) && displayValue % 1 !== 0;

      stars.push(
        <button
          key={i}
          type="button"
          className={cn(
            'rating-star',
            `rating-star--${size}`,
            isFilled && 'rating-star--filled',
            isHalfFilled && 'rating-star--half',
            !readonly && 'rating-star--interactive'
          )}
          onClick={() => handleStarClick(i)}
          onMouseEnter={() => handleStarHover(i)}
          onMouseLeave={handleStarLeave}
          disabled={readonly}
          aria-label={`${i} ${t('collaboration.stars')}`}
        >
          <Icon
            name={isFilled ? 'star-filled' : 'star'}
            size={size === 'sm' ? 'sm' : size === 'lg' ? 'lg' : 'md'}
          />
        </button>
      );
    }

    return stars;
  };

  return (
    <div className={cn('rating-component', className)}>
      <div className="rating-stars">
        {renderStars()}
      </div>

      {showCount && count > 0 && (
        <span className="rating-count">
          {t('collaboration.ratingCount', { count })}
        </span>
      )}

      {allowReview && (
        <RatingReviewDialog
          open={isDialogOpen}
          onClose={() => setIsDialogOpen(false)}
          rating={pendingRating}
          contentId={contentId}
          onSubmit={(rating, review) => {
            onRate?.(rating, review);
            setIsDialogOpen(false);
          }}
        />
      )}
    </div>
  );
};
```

### Rating Review Dialog

```typescript
// components/organisms/RatingReviewDialog.tsx
interface RatingReviewDialogProps {
  open: boolean;
  onClose: () => void;
  rating: number;
  contentId: string;
  onSubmit: (rating: number, review: string) => void;
}

const RatingReviewDialog: React.FC<RatingReviewDialogProps> = ({
  open,
  onClose,
  rating,
  contentId,
  onSubmit,
}) => {
  const { t } = useTranslation();
  const [review, setReview] = useState('');
  const [isSubmitting, setIsSubmitting] = useState(false);

  const handleSubmit = async () => {
    try {
      setIsSubmitting(true);
      await onSubmit(rating, review);
      setReview('');
      onClose();
    } catch (error) {
      console.error('Failed to submit rating:', error);
    } finally {
      setIsSubmitting(false);
    }
  };

  return (
    <Dialog open={open} onClose={onClose} size="md">
      <DialogHeader>
        <DialogTitle>{t('collaboration.rateContent')}</DialogTitle>
        <DialogDescription>
          {t('collaboration.rateContentDescription')}
        </DialogDescription>
      </DialogHeader>

      <div className="rating-review-form">
        <div className="rating-stars-display">
          <RatingComponent
            value={rating}
            readonly
            size="lg"
            showCount={false}
          />
        </div>

        <FormField label={t('collaboration.review')}>
          <Textarea
            value={review}
            onChange={(e) => setReview(e.target.value)}
            placeholder={t('collaboration.reviewPlaceholder')}
            rows={4}
            maxLength={1000}
          />
          <div className="review-character-count">
            {review.length}/1000
          </div>
        </FormField>
      </div>

      <DialogFooter>
        <Button
          variant="ghost"
          onClick={onClose}
          disabled={isSubmitting}
        >
          {t('common.cancel')}
        </Button>
        <Button
          variant="primary"
          onClick={handleSubmit}
          disabled={isSubmitting}
        >
          {isSubmitting ? <Spinner size="sm" /> : t('collaboration.submitRating')}
        </Button>
      </DialogFooter>
    </Dialog>
  );
};
```

---

## Comment System

### Comment Component

```typescript
// components/molecules/CommentComponent.tsx
interface CommentComponentProps {
  comment: Comment;
  onReply?: (parentId: string, content: string) => void;
  onEdit?: (id: string, content: string) => void;
  onDelete?: (id: string) => void;
  onReact?: (id: string, reaction: string) => void;
  level?: number;
  className?: string;
}

const CommentComponent: React.FC<CommentComponentProps> = ({
  comment,
  onReply,
  onEdit,
  onDelete,
  onReact,
  level = 0,
  className,
}) => {
  const { t } = useTranslation();
  const { user } = useAuth();
  const [isReplying, setIsReplying] = useState(false);
  const [isEditing, setIsEditing] = useState(false);
  const [replyContent, setReplyContent] = useState('');
  const [editContent, setEditContent] = useState(comment.content);

  const canEdit = user?.id === comment.userId || user?.permissions.includes('admin:comments');
  const canDelete = user?.id === comment.userId || user?.permissions.includes('admin:comments');

  const handleReply = () => {
    if (replyContent.trim()) {
      onReply?.(comment.id, replyContent);
      setReplyContent('');
      setIsReplying(false);
    }
  };

  const handleEdit = () => {
    if (editContent.trim() && editContent !== comment.content) {
      onEdit?.(comment.id, editContent);
      setIsEditing(false);
    }
  };

  const handleReact = (reaction: string) => {
    onReact?.(comment.id, reaction);
  };

  const formatContent = (content: string) => {
    // Convert mentions to links
    return content.replace(/@(\w+)/g, '<span class="mention">@$1</span>');
  };

  return (
    <div
      className={cn(
        'comment',
        `comment--level-${level}`,
        className
      )}
    >
      <div className="comment-header">
        <Avatar
          src={comment.user?.avatar}
          name={comment.user?.firstName || comment.user?.username}
          size="sm"
        />
        
        <div className="comment-meta">
          <span className="comment-author">
            {comment.user?.firstName} {comment.user?.lastName}
          </span>
          <span className="comment-time">
            {formatRelativeTime(comment.createdAt)}
          </span>
          {comment.isEdited && (
            <span className="comment-edited">
              {t('collaboration.edited')}
            </span>
          )}
        </div>

        <div className="comment-actions">
          <Button
            variant="ghost"
            size="sm"
            onClick={() => setIsReplying(!isReplying)}
          >
            {t('collaboration.reply')}
          </Button>
          
          {canEdit && (
            <Button
              variant="ghost"
              size="sm"
              onClick={() => setIsEditing(!isEditing)}
            >
              {t('common.edit')}
            </Button>
          )}
          
          {canDelete && (
            <Button
              variant="ghost"
              size="sm"
              onClick={() => onDelete?.(comment.id)}
            >
              {t('common.delete')}
            </Button>
          )}
        </div>
      </div>

      <div className="comment-content">
        {isEditing ? (
          <div className="comment-edit">
            <Textarea
              value={editContent}
              onChange={(e) => setEditContent(e.target.value)}
              rows={3}
            />
            <div className="comment-edit-actions">
              <Button
                variant="ghost"
                size="sm"
                onClick={() => setIsEditing(false)}
              >
                {t('common.cancel')}
              </Button>
              <Button
                variant="primary"
                size="sm"
                onClick={handleEdit}
              >
                {t('common.save')}
              </Button>
            </div>
          </div>
        ) : (
          <div
            className="comment-text"
            dangerouslySetInnerHTML={{ __html: formatContent(comment.content) }}
          />
        )}
      </div>

      {comment.attachments && comment.attachments.length > 0 && (
        <div className="comment-attachments">
          {comment.attachments.map((attachment) => (
            <AttachmentPreview
              key={attachment.id}
              attachment={attachment}
            />
          ))}
        </div>
      )}

      {comment.reactions && comment.reactions.length > 0 && (
        <div className="comment-reactions">
          {comment.reactions.map((reaction) => (
            <ReactionButton
              key={reaction.id}
              reaction={reaction}
              onReact={() => handleReact(reaction.type)}
            />
          ))}
        </div>
      )}

      {isReplying && (
        <div className="comment-reply">
          <Textarea
            value={replyContent}
            onChange={(e) => setReplyContent(e.target.value)}
            placeholder={t('collaboration.writeReply')}
            rows={3}
          />
          <div className="comment-reply-actions">
            <Button
              variant="ghost"
              size="sm"
              onClick={() => setIsReplying(false)}
            >
              {t('common.cancel')}
            </Button>
            <Button
              variant="primary"
              size="sm"
              onClick={handleReply}
            >
              {t('collaboration.reply')}
            </Button>
          </div>
        </div>
      )}

      {comment.replies && comment.replies.length > 0 && (
        <div className="comment-replies">
          {comment.replies.map((reply) => (
            <CommentComponent
              key={reply.id}
              comment={reply}
              onReply={onReply}
              onEdit={onEdit}
              onDelete={onDelete}
              onReact={onReact}
              level={level + 1}
            />
          ))}
        </div>
      )}
    </div>
  );
};
```

### Comments List

```typescript
// components/organisms/CommentsList.tsx
interface CommentsListProps {
  contentId: string;
  comments: Comment[];
  loading?: boolean;
  onCommentAdd: (content: string, parentId?: string) => void;
  onCommentUpdate: (id: string, content: string) => void;
  onCommentDelete: (id: string) => void;
  onCommentReact: (id: string, reaction: string) => void;
  onLoadMore?: () => void;
  hasMore?: boolean;
}

const CommentsList: React.FC<CommentsListProps> = ({
  contentId,
  comments,
  loading = false,
  onCommentAdd,
  onCommentUpdate,
  onCommentDelete,
  onCommentReact,
  onLoadMore,
  hasMore = false,
}) => {
  const { t } = useTranslation();
  const [newComment, setNewComment] = useState('');
  const [sortBy, setSortBy] = useState<'newest' | 'oldest' | 'popular'>('newest');

  const sortedComments = useMemo(() => {
    const sorted = [...comments];
    
    switch (sortBy) {
      case 'newest':
        return sorted.sort((a, b) => new Date(b.createdAt).getTime() - new Date(a.createdAt).getTime());
      case 'oldest':
        return sorted.sort((a, b) => new Date(a.createdAt).getTime() - new Date(b.createdAt).getTime());
      case 'popular':
        return sorted.sort((a, b) => (b.reactions?.length || 0) - (a.reactions?.length || 0));
      default:
        return sorted;
    }
  }, [comments, sortBy]);

  const handleAddComment = () => {
    if (newComment.trim()) {
      onCommentAdd(newComment);
      setNewComment('');
    }
  };

  const handleReply = (parentId: string, content: string) => {
    onCommentAdd(content, parentId);
  };

  return (
    <div className="comments-list">
      <div className="comments-header">
        <h3>{t('collaboration.comments')}</h3>
        
        <div className="comments-controls">
          <Select
            value={sortBy}
            onChange={(e) => setSortBy(e.target.value as any)}
            size="sm"
          >
            <option value="newest">{t('collaboration.newestFirst')}</option>
            <option value="oldest">{t('collaboration.oldestFirst')}</option>
            <option value="popular">{t('collaboration.mostPopular')}</option>
          </Select>
        </div>
      </div>

      <div className="comment-input">
        <Textarea
          value={newComment}
          onChange={(e) => setNewComment(e.target.value)}
          placeholder={t('collaboration.writeComment')}
          rows={3}
        />
        <div className="comment-input-actions">
          <Button
            variant="primary"
            onClick={handleAddComment}
            disabled={!newComment.trim()}
          >
            {t('collaboration.postComment')}
          </Button>
        </div>
      </div>

      <div className="comments-container">
        {loading && comments.length === 0 ? (
          <CommentsSkeleton />
        ) : (
          <>
            {sortedComments.map((comment) => (
              <CommentComponent
                key={comment.id}
                comment={comment}
                onReply={handleReply}
                onEdit={onCommentUpdate}
                onDelete={onCommentDelete}
                onReact={onCommentReact}
              />
            ))}
            
            {hasMore && (
              <div className="comments-load-more">
                <Button
                  variant="ghost"
                  onClick={onLoadMore}
                  disabled={loading}
                >
                  {loading ? <Spinner size="sm" /> : t('common.loadMore')}
                </Button>
              </div>
            )}
          </>
        )}
      </div>
    </div>
  );
};
```

---

## Real-time Collaboration

### WebSocket Integration

```typescript
// services/collaborationWebSocket.ts
class CollaborationWebSocket {
  private ws: WebSocket | null = null;
  private reconnectAttempts = 0;
  private maxReconnectAttempts = 5;
  private reconnectDelay = 1000;
  private subscriptions = new Map<string, Set<(data: any) => void>>();
  private isConnecting = false;

  constructor() {
    this.connect();
  }

  private connect() {
    if (this.isConnecting || this.ws?.readyState === WebSocket.OPEN) {
      return;
    }

    this.isConnecting = true;

    const token = tokenService.getAccessToken();
    const wsUrl = `${process.env.REACT_APP_WS_URL}/collaboration?token=${token}`;

    this.ws = new WebSocket(wsUrl);

    this.ws.onopen = () => {
      console.log('Collaboration WebSocket connected');
      this.isConnecting = false;
      this.reconnectAttempts = 0;
      this.reconnectDelay = 1000;
    };

    this.ws.onmessage = (event) => {
      const message = JSON.parse(event.data);
      this.handleMessage(message);
    };

    this.ws.onclose = () => {
      console.log('Collaboration WebSocket disconnected');
      this.isConnecting = false;
      this.attemptReconnect();
    };

    this.ws.onerror = (error) => {
      console.error('Collaboration WebSocket error:', error);
      this.isConnecting = false;
    };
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
    const { type, data, channel } = message;
    const subscribers = this.subscriptions.get(channel);
    
    if (subscribers) {
      subscribers.forEach(callback => callback({ type, data }));
    }
  }

  subscribe(channel: string, callback: (data: any) => void) {
    if (!this.subscriptions.has(channel)) {
      this.subscriptions.set(channel, new Set());
    }
    
    this.subscriptions.get(channel)!.add(callback);

    // Send subscription message
    this.send({
      type: 'subscribe',
      channel,
    });

    return () => {
      const subscribers = this.subscriptions.get(channel);
      if (subscribers) {
        subscribers.delete(callback);
        if (subscribers.size === 0) {
          this.subscriptions.delete(channel);
          this.send({
            type: 'unsubscribe',
            channel,
          });
        }
      }
    };
  }

  send(message: any) {
    if (this.ws?.readyState === WebSocket.OPEN) {
      this.ws.send(JSON.stringify(message));
    }
  }

  disconnect() {
    if (this.ws) {
      this.ws.close();
      this.ws = null;
    }
    this.subscriptions.clear();
  }
}

export const collaborationWebSocket = new CollaborationWebSocket();
```

### Real-time Updates Hook

```typescript
// hooks/useRealtimeCollaboration.ts
export const useRealtimeCollaboration = (contentId: string) => {
  const dispatch = useAppDispatch();
  const [isConnected, setIsConnected] = useState(false);

  useEffect(() => {
    const channel = `content:${contentId}`;
    
    const unsubscribe = collaborationWebSocket.subscribe(channel, (message) => {
      switch (message.type) {
        case 'comment_added':
          dispatch(
            collaborationSlice.actions.addComment(message.data)
          );
          break;
          
        case 'comment_updated':
          dispatch(
            collaborationSlice.actions.updateComment(message.data)
          );
          break;
          
        case 'comment_deleted':
          dispatch(
            collaborationSlice.actions.removeComment(message.data.id)
          );
          break;
          
        case 'rating_added':
          dispatch(
            collaborationSlice.actions.addRating(message.data)
          );
          break;
          
        case 'rating_updated':
          dispatch(
            collaborationSlice.actions.updateRating(message.data)
          );
          break;
          
        case 'bookmark_added':
          dispatch(
            collaborationSlice.actions.addBookmark(message.data)
          );
          break;
          
        case 'bookmark_removed':
          dispatch(
            collaborationSlice.actions.removeBookmark(message.data.id)
          );
          break;
          
        case 'user_typing':
          dispatch(
            collaborationSlice.actions.setUserTyping(message.data)
          );
          break;
          
        case 'user_stopped_typing':
          dispatch(
            collaborationSlice.actions.removeUserTyping(message.data.userId)
          );
          break;
      }
    });

    setIsConnected(true);

    return () => {
      unsubscribe();
      setIsConnected(false);
    };
  }, [contentId, dispatch]);

  const sendTypingIndicator = useCallback((isTyping: boolean) => {
    collaborationWebSocket.send({
      type: isTyping ? 'typing_start' : 'typing_stop',
      channel: `content:${contentId}`,
      data: {
        userId: useAuth.getState().user?.id,
        timestamp: Date.now(),
      },
    });
  }, [contentId]);

  return {
    isConnected,
    sendTypingIndicator,
  };
};
```

---

## Activity Feed

### Activity Feed Component

```typescript
// components/organisms/ActivityFeed.tsx
interface ActivityFeedProps {
  contentId?: string;
  userId?: string;
  limit?: number;
  showPagination?: boolean;
}

const ActivityFeed: React.FC<ActivityFeedProps> = ({
  contentId,
  userId,
  limit = 20,
  showPagination = true,
}) => {
  const { t } = useTranslation();
  const dispatch = useAppDispatch();
  const { items: activities, loading, pagination } = useAppSelector(
    (state) => state.collaboration.activity
  );

  const [page, setPage] = useState(1);

  useEffect(() => {
    dispatch(
      collaborationApi.endpoints.getActivity.initiate({
        contentId,
        userId,
        page,
        limit,
      })
    );
  }, [dispatch, contentId, userId, page, limit]);

  const loadMore = () => {
    setPage((prev) => prev + 1);
  };

  const renderActivityItem = (activity: ActivityItem) => {
    switch (activity.type) {
      case 'comment_added':
        return (
          <CommentActivity
            key={activity.id}
            activity={activity}
          />
        );
      case 'rating_added':
        return (
          <RatingActivity
            key={activity.id}
            activity={activity}
          />
        );
      case 'bookmark_added':
        return (
          <BookmarkActivity
            key={activity.id}
            activity={activity}
          />
        );
      case 'content_shared':
        return (
          <ShareActivity
            key={activity.id}
            activity={activity}
          />
        );
      default:
        return (
          <GenericActivity
            key={activity.id}
            activity={activity}
          />
        );
    }
  };

  return (
    <div className="activity-feed">
      <div className="activity-feed-header">
        <h3>{t('collaboration.activityFeed')}</h3>
      </div>

      <div className="activity-feed-items">
        {loading && activities.length === 0 ? (
          <ActivityFeedSkeleton />
        ) : (
          <>
            {activities.map(renderActivityItem)}
            
            {showPagination && pagination?.hasNext && (
              <div className="activity-feed-load-more">
                <Button
                  variant="ghost"
                  onClick={loadMore}
                  disabled={loading}
                >
                  {loading ? <Spinner size="sm" /> : t('common.loadMore')}
                </Button>
              </div>
            )}
          </>
        )}
      </div>
    </div>
  );
};
```

### Activity Item Components

```typescript
// components/molecules/CommentActivity.tsx
interface CommentActivityProps {
  activity: ActivityItem;
}

const CommentActivity: React.FC<CommentActivityProps> = ({ activity }) => {
  const { t } = useTranslation();

  return (
    <div className="activity-item activity-item--comment">
      <div className="activity-icon">
        <Icon name="comment" size="sm" />
      </div>
      
      <div className="activity-content">
        <div className="activity-text">
          <span className="activity-user">
            {activity.user?.firstName} {activity.user?.lastName}
          </span>
          <span className="activity-action">
            {t('collaboration.commentedOn')}
          </span>
          <Link to={`/documentation/${activity.contentId}`} className="activity-content-link">
            {activity.contentTitle}
          </Link>
        </div>
        
        <div className="activity-preview">
          "{activity.data.commentPreview}"
        </div>
        
        <div className="activity-time">
          {formatRelativeTime(activity.createdAt)}
        </div>
      </div>
    </div>
  );
};

// components/molecules/RatingActivity.tsx
interface RatingActivityProps {
  activity: ActivityItem;
}

const RatingActivity: React.FC<RatingActivityProps> = ({ activity }) => {
  const { t } = useTranslation();

  return (
    <div className="activity-item activity-item--rating">
      <div className="activity-icon">
        <Icon name="star" size="sm" />
      </div>
      
      <div className="activity-content">
        <div className="activity-text">
          <span className="activity-user">
            {activity.user?.firstName} {activity.user?.lastName}
          </span>
          <span className="activity-action">
            {t('collaboration.rated')}
          </span>
          <RatingComponent
            value={activity.data.rating}
            readonly
            size="sm"
            showCount={false}
          />
          <Link to={`/documentation/${activity.contentId}`} className="activity-content-link">
            {activity.contentTitle}
          </Link>
        </div>
        
        {activity.data.review && (
          <div className="activity-preview">
            "{activity.data.review}"
          </div>
        )}
        
        <div className="activity-time">
          {formatRelativeTime(activity.createdAt)}
        </div>
      </div>
    </div>
  );
};
```

---

## Sharing Features

### Share Dialog

```typescript
// components/organisms/ShareDialog.tsx
interface ShareDialogProps {
  open: boolean;
  onClose: () => void;
  contentId: string;
  contentType: string;
  title: string;
}

const ShareDialog: React.FC<ShareDialogProps> = ({
  open,
  onClose,
  contentId,
  contentType,
  title,
}) => {
  const { t } = useTranslation();
  const dispatch = useAppDispatch();
  const [shareUrl, setShareUrl] = useState('');
  const [shareType, setShareType] = useState<'public' | 'private' | 'team'>('public');
  const [permissions, setPermissions] = useState<SharePermission[]>(['view']);
  const [expiresAt, setExpiresAt] = useState<string>('');
  const [isCreating, setIsCreating] = useState(false);

  useEffect(() => {
    if (open) {
      // Generate initial share URL
      generateShareUrl();
    }
  }, [open]);

  const generateShareUrl = async () => {
    try {
      const response = await dispatch(
        collaborationApi.endpoints.shareContent.initiate({
          contentId,
          shareType,
          permissions,
          expiresAt: expiresAt || undefined,
        })
      ).unwrap();
      
      setShareUrl(response.shareUrl);
    } catch (error) {
      console.error('Failed to generate share URL:', error);
    }
  };

  const handleCopyLink = async () => {
    try {
      await navigator.clipboard.writeText(shareUrl);
      toast.success(t('collaboration.linkCopied'));
    } catch (error) {
      toast.error(t('collaboration.copyLinkError'));
    }
  };

  const handleShareTypeChange = async (newShareType: typeof shareType) => {
    setShareType(newShareType);
    setIsCreating(true);
    
    try {
      const response = await dispatch(
        collaborationApi.endpoints.shareContent.initiate({
          contentId,
          shareType: newShareType,
          permissions,
          expiresAt: expiresAt || undefined,
        })
      ).unwrap();
      
      setShareUrl(response.shareUrl);
    } catch (error) {
      console.error('Failed to update share:', error);
    } finally {
      setIsCreating(false);
    }
  };

  const handlePermissionsChange = async (newPermissions: SharePermission[]) => {
    setPermissions(newPermissions);
    setIsCreating(true);
    
    try {
      const response = await dispatch(
        collaborationApi.endpoints.shareContent.initiate({
          contentId,
          shareType,
          permissions: newPermissions,
          expiresAt: expiresAt || undefined,
        })
      ).unwrap();
      
      setShareUrl(response.shareUrl);
    } catch (error) {
      console.error('Failed to update permissions:', error);
    } finally {
      setIsCreating(false);
    }
  };

  const shareOptions = [
    {
      type: 'public' as const,
      label: t('collaboration.publicShare'),
      description: t('collaboration.publicShareDescription'),
      icon: 'globe',
    },
    {
      type: 'private' as const,
      label: t('collaboration.privateShare'),
      description: t('collaboration.privateShareDescription'),
      icon: 'lock',
    },
    {
      type: 'team' as const,
      label: t('collaboration.teamShare'),
      description: t('collaboration.teamShareDescription'),
      icon: 'users',
    },
  ];

  return (
    <Dialog open={open} onClose={onClose} size="md">
      <DialogHeader>
        <DialogTitle>{t('collaboration.shareContent')}</DialogTitle>
        <DialogDescription>
          {t('collaboration.shareContentDescription', { title })}
        </DialogDescription>
      </DialogHeader>

      <div className="share-dialog">
        <div className="share-url-section">
          <FormField label={t('collaboration.shareUrl')}>
            <div className="share-url-input">
              <Input
                value={shareUrl}
                readOnly
                placeholder={t('collaboration.generatingUrl')}
              />
              <Button
                variant="ghost"
                onClick={handleCopyLink}
                disabled={!shareUrl}
              >
                <Icon name="copy" />
              </Button>
            </div>
          </FormField>
        </div>

        <div className="share-options-section">
          <FormField label={t('collaboration.shareType')}>
            <div className="share-type-options">
              {shareOptions.map((option) => (
                <button
                  key={option.type}
                  className={cn(
                    'share-type-option',
                    shareType === option.type && 'share-type-option--active'
                  )}
                  onClick={() => handleShareTypeChange(option.type)}
                >
                  <Icon name={option.icon} size="lg" />
                  <div className="share-type-info">
                    <div className="share-type-label">{option.label}</div>
                    <div className="share-type-description">{option.description}</div>
                  </div>
                </button>
              ))}
            </div>
          </FormField>
        </div>

        {shareType !== 'public' && (
          <div className="share-permissions-section">
            <FormField label={t('collaboration.permissions')}>
              <div className="share-permissions">
                {[
                  { value: 'view', label: t('collaboration.canView') },
                  { value: 'comment', label: t('collaboration.canComment') },
                  { value: 'edit', label: t('collaboration.canEdit') },
                ].map((permission) => (
                  <Checkbox
                    key={permission.value}
                    checked={permissions.includes(permission.value as SharePermission)}
                    onChange={(checked) => {
                      const newPermissions = checked
                        ? [...permissions, permission.value as SharePermission]
                        : permissions.filter((p) => p !== permission.value);
                      handlePermissionsChange(newPermissions);
                    }}
                  >
                    {permission.label}
                  </Checkbox>
                ))}
              </div>
            </FormField>
          </div>
        )}

        <div className="share-expiry-section">
          <FormField label={t('collaboration.expiresAt')}>
            <Input
              type="datetime-local"
              value={expiresAt}
              onChange={(e) => setExpiresAt(e.target.value)}
              min={new Date().toISOString().slice(0, 16)}
            />
          </FormField>
        </div>

        <div className="share-social-section">
          <div className="share-social-label">{t('collaboration.shareVia')}</div>
          <div className="share-social-buttons">
            <SocialShareButton
              platform="twitter"
              url={shareUrl}
              title={title}
            />
            <SocialShareButton
              platform="linkedin"
              url={shareUrl}
              title={title}
            />
            <SocialShareButton
              platform="email"
              url={shareUrl}
              title={title}
            />
          </div>
        </div>
      </div>

      <DialogFooter>
        <Button
          variant="ghost"
          onClick={onClose}
        >
          {t('common.close')}
        </Button>
      </DialogFooter>
    </Dialog>
  );
};
```

---

## Integration with Search

### Search Result Collaboration Indicators

```typescript
// components/molecules/SearchResultCard.tsx
interface SearchResultCardProps {
  result: SearchResult;
  onBookmark: (contentId: string) => void;
  onRate: (contentId: string, rating: number) => void;
}

const SearchResultCard: React.FC<SearchResultCardProps> = ({
  result,
  onBookmark,
  onRate,
}) => {
  const { t } = useTranslation();

  return (
    <div className="search-result-card">
      <div className="search-result-header">
        <h3 className="search-result-title">
          <Link to={`/documentation/${result.contentId}`}>
            {result.title}
          </Link>
        </h3>
        
        <div className="search-result-meta">
          <span className="search-result-type">{result.contentType}</span>
          <span className="search-result-technology">{result.technology.name}</span>
          <VersionTag version={result.technology.version} />
        </div>
      </div>

      <div className="search-result-content">
        <p className="search-result-description">
          {result.description}
        </p>
      </div>

      <div className="search-result-collaboration">
        <div className="collaboration-indicators">
          <div className="rating-indicator">
            <RatingComponent
              value={result.averageRating}
              count={result.ratingCount}
              readonly
              size="sm"
            />
          </div>
          
          <div className="bookmark-indicator">
            <Icon name="bookmark" size="sm" />
            <span>{result.bookmarkCount}</span>
          </div>
          
          <div className="comment-indicator">
            <Icon name="comment" size="sm" />
            <span>{result.commentCount}</span>
          </div>
        </div>

        <div className="collaboration-actions">
          <BookmarkButton
            contentId={result.contentId}
            contentType={result.contentType}
            title={result.title}
            variant="icon"
            size="sm"
          />
          
          <RatingComponent
            contentId={result.contentId}
            value={result.userRating}
            size="sm"
            allowReview
            onRate={onRate}
          />
        </div>
      </div>
    </div>
  );
};
```

---

## Conclusion

The collaboration components architecture provides a comprehensive set of features for user interaction and engagement within the DocVerse-AI platform. The implementation ensures:

1. **Seamless Integration**: All collaboration features work together harmoniously
2. **Real-time Updates**: WebSocket integration for live collaboration
3. **User-Friendly Interface**: Intuitive components with clear feedback
4. **Scalable Design**: Components can handle large amounts of data efficiently
5. **Accessibility**: All components follow WCAG guidelines
6. **Performance**: Optimized rendering with memoization and lazy loading

The architecture supports the full collaboration lifecycle from bookmarking and rating to commenting and sharing, with real-time updates that enhance the user experience and foster community engagement.