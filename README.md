# Shustagram

A photo-sharing project with a Vue web interface, a Swift iOS app and a Node.js backend. Users can publish photos, remove their posts, like photos and leave comments.

**Project status** — The original hosted demo is offline. The source is available here for review. Running the clients requires a configured backend and storage services.

## Follow a post through the app

| Component | Where to look |
| --- | --- |
| Web | [Vue and browser scripts](shustagram-web/shustagram/assets/js/) and [HTML views](shustagram-web/shustagram/views/) |
| Server | [Sails.js controllers](shustagram-web/shustagram/api/controllers/) and [Waterline models](shustagram-web/shustagram/api/models/) |
| iOS | [Swift client](shustagram-ios/shustagram/shustagram/) and [Xcode workspace](shustagram-ios/shustagram/shustagram.xcworkspace/) |

The original application used MongoDB Atlas for records and sessions, and Amazon S3 for post images and profile photos. The iOS client was developed with Xcode 12.
