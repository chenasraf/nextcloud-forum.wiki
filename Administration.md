As an administrator, you have access to powerful tools for managing and moderating your forum.

## Getting Started

1. **Access the Admin Panel** - Users with admin roles can access the administration interface
2. **Set Up Categories** - Create category headers and categories to organize discussions
3. **Configure Roles & Permissions** - Define roles and set granular permissions per category
4. **Customize BBCodes** - Enable/disable formatting tags or create custom ones

## Key Admin Tasks

### Category Management

Organize your forum by creating:

- **Category Headers** - Grouping sections (e.g., "General Discussion", "Support")
- **Categories** - Individual discussion areas within headers
- Use drag-and-drop to reorder categories and headers
- Customize category appearance with colors and text contrast settings

### Permission System

Control access with multiple permission levels:

- **Global Permissions** - Role-level (admin tools access, role editing, category management)
- **Category Permissions** - Per-role or per-team, per-category (view, post, reply, moderate)
- **Team Permissions** - Assign permissions to Nextcloud Teams for easier bulk management

### Role Management

- Create custom roles with names, descriptions, and color coding (light/dark theme variants)
- Assign multiple roles to users
- Default roles: Admin (full access), Moderator (moderation tools), User (basic access), Guest
  (limited access)
- Guest and Default roles cannot have moderator permissions

### Team-Based Permissions

In addition to role-based permissions, you can assign category permissions directly to Nextcloud
Teams:

- Teams have the same permission levels as roles (view, post, reply, moderate)
- Useful for granting access to organizational groups without creating custom roles
- Managed through the category edit interface under the permissions table

### User Management

- View all forum users and their statistics
- Assign forum roles to Nextcloud users
- Track user activity (post count, thread count, join date)

### Moderation Tools

- **Lock threads** - Prevent new replies
- **Pin threads** - Feature important discussions at the top
- **Hide threads** - Remove inappropriate content from view
- **Move threads** - Relocate threads between categories (requires moderate permission on target
  category)

### BBCode Management

- Enable/disable built-in formatting tags
- Create custom BBCodes with HTML templates
- Built-in support: `[b]`, `[i]`, `[u]`, `[s]`, `[code]`, `[url]`, `[email]`, `[img]`, `[quote]`,
  `[youtube]`, `[list]`, `[color]`, `[size]`, `[font]`, `[left]`, `[center]`, `[right]`,
  `[spoiler]`, `[attachment]`, and more

### Statistics & Monitoring

The admin dashboard displays:

- Total users, threads, posts, and categories
- Recent activity metrics
- User statistics (top posters, recent activity)

### Dashboard Widgets

The forum provides Nextcloud Dashboard widgets that users can add to their dashboard:

- **Recent Activity** - Shows the latest threads and replies
- **Top Threads** - Most viewed threads
- **Top Categories** - Most active categories by thread count

All widgets respect user permissions and only show content from accessible categories.

### Guest Access

The Forum app supports optional guest access, allowing unauthenticated users to participate in forum
discussions.

#### Enabling Guest Access

1. Navigate to **Forum Admin → Forum settings**
2. Enable the "Allow guest access" option
3. Configure guest role permissions under **Admin → Roles → Guest**
4. Set per-category access permissions for the guest role

#### Guest Capabilities

**Guests can:**

- View threads and posts in categories with guest access enabled
- Create threads and post replies (when guest role has post/reply permissions)
- Search forum content
- View user profiles and statistics

**Guests cannot:**

- Subscribe to threads or use bookmarks
- Access user preferences or templates
- View read/unread status
- Moderate categories
- Access admin tools
- Be mentioned in posts

Guest identities are tracked via session tokens with auto-generated display names.

### App Initialization

When the forum app is first installed, an initialization screen guides the administrator through
setting up default data (roles, categories, permissions, and BBCodes). This can also be triggered
manually via the `forum:repair-seeds` OCC command.

### Best Practices

- Set Clear Permissions - Define who can view, post, and moderate in each category
- Create Organized Categories - Use descriptive names and logical groupings
- Enable Relevant BBCodes - Only enable formatting tags your users need
- Assign Moderators - Distribute moderation responsibilities with the Moderator role
- Monitor Activity - Regularly check the dashboard for unusual activity
- Rebuild Stats Periodically - Use OCC commands to keep statistics accurate
