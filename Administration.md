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

### Permission System
Control access with two permission levels:
- **Global Permissions** - Role-level (admin tools access, role editing, category management)
- **Category Permissions** - Per-role, per-category (view, post, reply, moderate)

### Role Management
- Create custom roles with names, descriptions, and color coding
- Assign multiple roles to users
- Default roles: Admin (full access), Moderator (moderation tools), User (basic access)

### User Management
- View all forum users and their statistics
- Assign forum roles to Nextcloud users
- Track user activity (post count, thread count, join date)

### Moderation Tools
- **Lock threads** - Prevent new replies
- **Pin threads** - Feature important discussions at the top
- **Delete threads** - Remove inappropriate content from view

### BBCode Management
- Enable/disable built-in formatting tags
- Create custom BBCodes with HTML templates
- Built-in support: `[b]`, `[i]`, `[u]`, `[code]`, `[url]`, `[img]`, `[list]`, `[attachment]`, and more

### Statistics & Monitoring

  The admin dashboard displays:
  - Total users, threads, posts, and categories
  - Recent activity metrics
  - User statistics (top posters, recent activity)

### Guest Access

The Forum app supports optional guest access, allowing unauthenticated users to view forum content
without requiring a Nextcloud account.

#### Enabling Guest Access

1. Navigate to **Forum Admin → Forum settings**
2. Enable the "Allow guest access" option
3. Configure guest role permissions under **Admin → Roles → Guest**
4. Set per-category access permissions for the guest role

#### Guest Capabilities

**Guests can:**

- View threads and posts in categories with guest access enabled
- Search forum content
- View user profiles and statistics

**Guests cannot:**

- Create threads or post replies
- Subscribe to threads
- Access user preferences
- View read/unread status
- Moderate categories
- Access admin tools

### Best Practices

  - Set Clear Permissions - Define who can view, post, and moderate in each category
  - Create Organized Categories - Use descriptive names and logical groupings
  - Enable Relevant BBCodes - Only enable formatting tags your users need
  - Assign Moderators - Distribute moderation responsibilities with the Moderator role
  - Monitor Activity - Regularly check the dashboard for unusual activity
  - Rebuild Stats Periodically - Use OCC commands to keep statistics accurate