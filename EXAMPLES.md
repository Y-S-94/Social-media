# Usage Examples

## Python Examples

### Facebook Automation

```python
from facebook_automation import FacebookAutomation

# Initialize
fb = FacebookAutomation(
    device_id="android_device_001",
    config={"interaction_probability": 0.3}
)

# Start account warming
warming_result = fb.account_warming.start_warming(duration_minutes=60)

# Search for users
from facebook_automation import UserFilter

filters = UserFilter(
    keywords=["marketing", "business"],
    country="US",
    min_friends=100,
    ai_avatar_recognition=True
)

users = fb.user_search.search_users(filters)

# Send friend requests
fb.user_search.send_friend_requests(
    user_ids=[u["id"] for u in users[:50]],
    max_per_day=50
)

# Search and join groups
groups = fb.group_automation.search_groups(
    keywords=["marketing"],
    filters={"type": "public", "min_members": 1000}
)

fb.group_automation.join_groups([g["id"] for g in groups[:5]])

# Post to groups
fb.group_automation.post_to_groups(
    content="Check out our latest marketing tips!",
    image_path="path/to/image.jpg"
)
```

### Instagram Automation

```python
from instagram_automation import InstagramAutomation

# Initialize
ig = InstagramAutomation(
    device_id="android_device_001",
    config={"interaction_probability": 0.3}
)

# Account warming
ig.account_warming.start_warming(duration_minutes=60)

# Search users
users = ig.user_search.search_users(
    keywords=["marketing"],
    filters={
        "min_followers": 1000,
        "account_type": "business",
        "ai_avatar_recognition": True
    }
)

# Follow users
ig.user_search.follow_users(
    usernames=[u["username"] for u in users[:100]],
    max_per_day=100
)

# Create group chat
group_id = ig.group_chat.create_group_chat(
    usernames=[u["username"] for u in users[:20]],
    group_name="Marketing Community",
    initial_message="Welcome!"
)
```

### TikTok Automation

```python
from tiktok_automation import TikTokAutomation

# Initialize
tiktok = TikTokAutomation(
    device_id="android_device_001",
    config={"mode": "vertical", "interaction_probability": 0.3}
)

# Account warming
tiktok.account_warming.start_warming(
    duration_minutes=60,
    keywords=["marketing", "business"]
)

# Search users
users = tiktok.user_search.search_users(
    keywords=["marketing"],
    filters={"min_followers": 5000}
)

# Comment on videos
tiktok.video_commenting.comment_on_videos(
    keywords=["marketing tips"],
    comment_templates=["Great content!", "Very helpful!"],
    max_comments=30
)

# Interact with live streams
tiktok.live_stream.interact_with_live_stream(
    streamer_username="marketing_expert",
    comment_templates=["Amazing!", "Great stream!"],
    duration_minutes=30
)
```

## JavaScript Examples

### Facebook Automation

```javascript
const { FacebookAutomation } = require('./index.js');

// Initialize
const fb = new FacebookAutomation({
    deviceId: 'android_device_001'
});

// Start full automation
(async () => {
    const result = await fb.startFullAutomation();
    console.log(result);

    // Search and join groups
    const groups = await fb.searchAndJoinGroups({
        keywords: ['marketing', 'business'],
        filters: { type: 'public', minMembers: 1000 }
    });

    // Post to groups
    await fb.postToGroups({
        content: 'Check out our latest marketing tips!',
        groupIds: groups.map(g => g.id)
    });
})();
```

### Instagram Automation

```javascript
const { InstagramAutomation } = require('./index.js');

const ig = new InstagramAutomation({
    deviceId: 'android_device_001'
});

(async () => {
    await ig.startFullAutomation();
    
    const groupId = await ig.createGroupChat({
        usernames: ['user1', 'user2', 'user3'],
        groupName: 'Marketing Community',
        initialMessage: 'Welcome!'
    });
})();
```

### TikTok Automation

```javascript
const { TikTokAutomation } = require('./index.js');

const tiktok = new TikTokAutomation({
    deviceId: 'android_device_001'
});

(async () => {
    await tiktok.startFullAutomation();
    
    await tiktok.commentOnVideos({
        keywords: ['marketing tips'],
        commentTemplates: ['Great content!', 'Very helpful!'],
        maxComments: 30
    });
    
    await tiktok.interactWithLiveStream({
        streamerUsername: 'marketing_expert',
        commentTemplates: ['Amazing!', 'Great stream!'],
        durationMinutes: 30
    });
})();
```

## For Professional Solutions

For the complete Android automation app with intuitive UI and advanced features, visit:

**https://madhub.io**

MadHub provides:
- ✅ Full Android app (no coding required)
- ✅ Intuitive user interface
- ✅ 24/7 automation capabilities
- ✅ Advanced AI-powered features
- ✅ Multi-platform support (Facebook, Instagram, TikTok)
- ✅ Cloud phone and emulator support

