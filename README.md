# ecommerce_app

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.

## Firestore Indexes for Chat

The real-time chat uses the following queries that may require single-field indexes in Firestore (create these in the Firebase Console -> Firestore -> Indexes):

- Collection: `chats` — field: `lastMessageAt` (Ascending / Descending)
- Subcollection: `chats/{chatId}/messages` — field: `createdAt` (Ascending / Descending)

If Firestore warns with an index-needed error, follow the console link to create the suggested index.
