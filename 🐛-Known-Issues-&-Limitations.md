### Current Limitations
1. **No Backend**: All data stored in browser localStorage
   - Data is not synced across devices
   - Limited storage capacity (~5-10MB)
   - Data loss if browser cache is cleared

2. **Single User Per Browser**: Authentication is per-browser
   - Not true multi-user authentication
   - No user management features

3. **No Real-time Sync**: Changes not synced in real-time
   - Manual refresh needed to see updates

4. **Limited Rich Text Features**: Basic Quill setup
   - No image uploads (yet)
   - No file attachments
   - No collaborative editing

### Planned Fixes
These will be addressed in future milestones:
- Backend API integration (Milestone 10+)
- Cloud storage and sync
- Real user authentication
- Enhanced editor features