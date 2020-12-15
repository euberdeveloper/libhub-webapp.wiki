## APIs
The APIs are written in Typescript, using the Expressjs framework.

## Database
Our project uses a mongodb cluster, the cluster's structure is the following:<br>
Users:
```
interface User {
    _id: string;
    username: string;
    password: string;
    name: string;
    surname: string;
    email: string;
    verified: boolean;
    verificationToken: string | null;
    recoverPasswordToken: string | null;
    avatar: string | null;
    friends: string[];
}
```
Labels:
```
interface Label {
    _id: string;
    userId: string;
    name: string;
    description: string | null;
    colour: string | null;
    children: string[];
    parent: string | null;
}
```
Library:
```
interface Library {
    _id: string;
    name: string;
    owners: string[];
    schema: LibrarySchema;
}
```
Library Schema:
```
interface LibrarySchema {
    resources: string[];
    ubications: string[];
}
```
Review:
```
interface Review {
    title: string;
    text: string;
    rate: number;
}
```
Book:
```
interface Book {
    _id: string;
    libraryId: string;
    isbn: string | null;
    title: string;
    authors: string[];
    publisher: string | null;
    publicationYear: Date | null;
    edition: string | null;
    condition: string | null;
    ubication: string;
    labels: string[];
    pictures: string[];
    notes: string | null;
    reviews: Review[];
}
```
FriendRequest:
```
interface FriendRequests {
    _id: string;
    requestBy: string;
    requestTo: string;
    createdOn: Date;
}
```
Chat:
```
interface Chat {
    _id: string;
    users: [string, string];
    createdOn: Date;
}
```
Chat Message:
```
interface ChatMessage {
    _id: string;
    chatId: string;
    author: string;
    text: string;
    date: string;
    visualized: boolean;
}
```