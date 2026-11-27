# Redis Sets Deep Dive

Redis Sets are unordered collections of unique strings. They are perfect for membership tests, deduplication, and set operations like unions and intersections.

## 1. Fundamentals

### Key Differences from Lists
- Unordered (vs. ordered list)
- No duplicates allowed (vs. duplicates allowed)
- O(1) membership testing (vs. O(N))
- Set operations supported (union, intersection, difference)
- Perfect for relationship modeling

### Basic Operations

#### Adding Members
```redis
# Add single member
SADD users:online "user:123"

# Add multiple members
SADD users:online "user:456" "user:789"

# Add returns count of new members added
SADD users:online "user:123"  # Returns 0 (already exists)
```

#### Testing Membership
```redis
# Check if member exists
SISMEMBER users:online "user:123"  # Returns 1 (true)

# Check multiple members (Redis 6.2+)
SMISMEMBER users:online "user:123" "user:456" "user:999"
```

#### Removing Members
```redis
# Remove single member
SREM users:online "user:123"

# Remove multiple members
SREM users:online "user:456" "user:789"
```

#### Getting Set Contents
```redis
# Get all members
SMEMBERS users:online

# Get random members
SRANDMEMBER users:online 2  # Get 2 random members
SPOP users:online  # Get and remove a random member
```

## 2. Set Operations

### Basic Set Operations
```redis
# Get set size
SCARD users:online

# Get all members
SMEMBERS users:premium

# Get random members without removing
SRANDMEMBER users:active 3

# Remove and return random members
SPOP users:waitlist 2
```

### Set Combinations

#### Union Operations
```redis
# Union of sets (users in either group)
SUNION users:group1 users:group2

# Store union result
SUNIONSTORE users:all users:group1 users:group2
```

#### Intersection Operations
```redis
# Intersection of sets (users in both groups)
SINTER users:premium users:active

# Store intersection result
SINTERSTORE users:premium_active users:premium users:active
```

#### Difference Operations
```redis
# Difference (in first set but not others)
SDIFF users:all users:blocked

# Store difference result
SDIFFSTORE users:valid users:all users:blocked
```

## 3. Common Use Cases

### User Management
```redis
# Track online users
SADD users:online "user:123"
SREM users:online "user:123"  # When user logs out

# User roles and permissions
SADD user:123:roles "admin" "editor"
SISMEMBER user:123:roles "admin"  # Check role
```

### Feature Management
```redis
# Feature flags
SADD features:enabled "dark_mode" "beta_ui"
SISMEMBER features:enabled "dark_mode"

# User features
SADD user:123:features "pro_account" "custom_theme"
```

### Relationship Modeling
```redis
# Following/Followers
SADD user:123:following "user:456"
SADD user:456:followers "user:123"

# Common friends
SINTER user:123:friends user:456:friends
```

### Tag Systems
```redis
# Add tags to item
SADD item:456:tags "electronics" "gadgets" "new"

# Find items with specific tags
SINTER item:*:tags "electronics" "gadgets"

# Suggest related tags
SUNION item:456:tags item:789:tags
```

## 4. Performance Characteristics

### Time Complexity
- SADD, SREM, SISMEMBER: O(1)
- SMEMBERS: O(N)
- SINTER, SUNION, SDIFF: O(N*M) where N is size of smallest set
- SPOP, SRANDMEMBER: O(1)

### Memory Usage
- Overhead per set: about 56 bytes
- Each member: string size + about 8 bytes
- No duplicates saves memory
- Memory scales linearly with unique members

### Performance Tips
- Use SSCAN for large sets instead of SMEMBERS
- Prefer SMISMEMBER over multiple SISMEMBER calls
- Store operation results with SINTERSTORE for frequent queries
- Use SCARD to check size before expensive operations

## 5. Best Practices

### Set Design
```redis
# Use descriptive key names
SADD user:123:permissions "read" "write"  # Good
SADD u123:p "r" "w"  # Bad (not descriptive)

# Combine multiple sets for complex queries
SINTERSTORE result user:123:roles user:active user:verified
```

### Memory Management
- Set appropriate TTLs for temporary sets
- Use SSCAN for iterating large sets
- Clean up temporary operation results
- Monitor set sizes regularly

### Error Handling
```redis
# Check existence before operations
EXISTS users:online

# Handle missing sets gracefully
SMEMBERS users:nonexistent  # Returns empty array

# Use MULTI/EXEC for atomic operations
MULTI
SADD users:online "user:123"
SREM users:offline "user:123"
EXEC
```

## 6. Common Patterns

### Rate Limiting
```redis
# Track API calls per minute
SADD api:calls:1min "user:123:endpoint1"
EXPIRE api:calls:1min 60

# Check rate limit
SCARD api:calls:1min
```

### Deduplication
```redis
# Track unique visitors
SADD visitors:today "user:123"
SCARD visitors:today  # Get unique count
```

### Random Selection
```redis
# Pick random winners
SADD raffle:entries "user:123" "user:456"
SRANDMEMBER raffle:entries 3  # Pick 3 random winners
```

### Tagging System
```redis
# Add tags
SADD post:123:tags "redis" "database" "nosql"

# Find common tags
SINTER post:123:tags post:456:tags

# Get popular tags
SUNION post:*:tags
```

## 7. Production Considerations

### Monitoring
- Track set sizes with SCARD
- Monitor memory usage
- Watch for slow set operations
- Check operation frequency

### Scaling
- Use SSCAN for pagination
- Shard large sets if needed
- Cache frequent operation results
- Consider Redis Cluster for very large sets

### Maintenance
- Regular cleanup of temporary sets
- Monitor and adjust TTLs
- Backup strategy for critical sets
- Document set schemas and purposes

## 8. When to Use Sets vs Other Types
- Use Sets when you need:
  - Unique item collections
  - Fast membership testing
  - Set operations (union, intersection)
  - Random member selection
- Consider Sorted Sets when you need:
  - Ordered unique items
  - Score-based ranking
  - Range queries
- Use Lists when you need:
  - Ordered items with duplicates
  - Stack/queue operations
  - Position-based access 