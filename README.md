# Next.js Backend, Data Fetching, Mutations, and Caching Notes

These notes summarize the concepts learned in this project from lessons 157 to 180.

## 1. Module Goal

This project teaches how a Next.js app can work with backend data, local databases, server actions, form submissions, image uploads, cache revalidation, and optimistic UI updates.

The main idea is:

- Fetch data efficiently.
- Mutate data safely.
- Give users useful feedback.
- Keep the UI fresh after changes.
- Avoid exposing private credentials.

## 2. Adding a Backend

A backend is needed when the app must:

- Store data permanently.
- Read data from a database.
- Protect private credentials.
- Run trusted server-side logic.
- Handle mutations like creating posts or liking posts.

In this project, backend logic is handled inside the Next.js app using:

- Server components
- Server actions
- Local SQLite database
- Cloudinary image upload

## 3. Client-Side Data Fetching

Client-side data fetching means data is loaded in the browser after the page first renders.

Example idea:

```js
useEffect(() => {
  fetch('/api/posts')
    .then(response => response.json())
    .then(data => setPosts(data));
}, []);
```

Advantages:

- Useful for highly interactive data.
- Works well when data changes often.
- Keeps initial server response simple.

Disadvantages:

- User may see loading state first.
- Slower first meaningful content.
- Not ideal for SEO-critical data.
- Requires client components.

## 4. Server-Side Data Fetching

Server-side data fetching means the server loads data before sending the page to the browser.

In this project:

```js
const posts = await getPosts();
```

This is used in server components like page components.

Advantages:

- Faster visible content.
- Better SEO.
- Private database logic stays on the server.
- No need to expose database credentials to the browser.

Disadvantages:

- Less interactive by default.
- Caching behavior must be understood.

## 5. Why Fetch Directly From the Source?

In traditional apps, the frontend often calls a separate backend API.

In Next.js server components, the app can often fetch directly from the data source:

```js
import { getPosts } from '@/lib/posts';

export default async function FeedPage() {
  const posts = await getPosts();
  return <Posts posts={posts} />;
}
```

This avoids unnecessary internal API calls.

Instead of:

```txt
Component -> API route -> Database
```

Next.js can do:

```txt
Server Component -> Database
```

This is simpler and often faster.

## 6. Loading Fallbacks

When a route or component is loading data, Next.js can show a fallback UI.

Route-level loading:

```txt
app/feed/loading.js
```

This file is automatically shown while the route is loading.

Example:

```js
export default function Loading() {
  return <p>Loading...</p>;
}
```

Use loading fallbacks when data fetching may take noticeable time.

## 7. Migrating to a Local Database

This project uses SQLite through `better-sqlite3`.

Database file:

```txt
posts.db
```

Database helper:

```txt
lib/posts.js
```

Important tables:

- `users`
- `posts`
- `likes`

The database stores:

- Post title
- Post content
- Image URL
- User information
- Like status

Important note: `posts.db` should usually be ignored in Git for learning projects because it is generated local data.

## 8. Granular Data Fetching With Suspense

`Suspense` allows only part of the page to wait for data while the rest of the page renders.

Example pattern:

```js
import { Suspense } from 'react';

<Suspense fallback={<p>Loading recent posts...</p>}>
  <LatestPosts />
</Suspense>
```

Why this is useful:

- The full page does not need to wait.
- Slow sections can show their own loading state.
- The user sees available content earlier.

## 9. Mutations

A mutation is any action that changes data.

Examples:

- Creating a post
- Uploading an image
- Liking a post
- Deleting a post
- Updating profile data

In this project, mutations are handled with server actions.

## 10. Form Actions

HTML forms can call server actions directly.

Example:

```js
<form action={createPost}>
  <input name="title" />
  <input name="image" type="file" />
  <textarea name="content" />
  <button>Submit</button>
</form>
```

The server action receives `formData`.

```js
export async function createPost(formData) {
  const title = formData.get('title');
}
```

## 11. Server Actions

Server actions run on the server and can perform backend work.

Example:

```js
"use server";

export async function createPost(prevState, formData) {
  const title = formData.get('title');
}
```

Server actions are useful for:

- Reading form data
- Validating input
- Writing to a database
- Uploading files
- Revalidating cached pages
- Redirecting after success

## 12. Storing Data in the Database

After form data is validated, the post is stored in SQLite.

Example from the project:

```js
await storePost({
  imageUrl,
  title,
  content,
  userId: 1,
});
```

The database insert happens in `lib/posts.js`.

## 13. User Feedback With `useFormStatus`

`useFormStatus` gives information about the current form submission.

It is useful for submit buttons.

Example:

```js
const { pending } = useFormStatus();
```

Then the button can show a loading state:

```js
<button disabled={pending}>
  {pending ? 'Submitting...' : 'Create Post'}
</button>
```

Important: `useFormStatus` must be used inside a component rendered within the form.

## 14. User Feedback With `useFormState`

`useFormState` allows a server action to return state back to the client.

This is useful for validation errors.

Client component:

```js
const [state, formAction] = useFormState(createPost, {});
```

Form:

```js
<form action={formAction}>
```

Server action:

```js
return {
  errors: ['Title is required'],
};
```

## 15. Validating User Input

Before storing data, always validate form input.

In this project, validation checks:

- Title is not empty.
- Content is not empty.
- Image exists.

Example:

```js
let errors = [];

if (!title || title.trim().length === 0) {
  errors.push('Title is required');
}
```

If there are errors:

```js
return { errors };
```

This prevents invalid data from entering the database.

## 16. Adjusting Server Actions for `useFormState`

When using `useFormState`, the server action receives two arguments:

```js
export async function createPost(prevState, formData) {
}
```

The first argument is the previous state.
The second argument is the submitted form data.

Without `useFormState`, the action usually receives only `formData`.

## 17. Storing Server Actions in Separate Files

Server actions can be stored in a separate file.

Example:

```txt
actions/posts.js
```

The file should include:

```js
"use server";
```

This keeps page and component files cleaner.

## 18. `"use server"` Does Not Guarantee Every Import Is Safe

`"use server"` marks exported functions in that file as server actions, but you still need to be careful with what gets imported where.

Important rule:

- Server-only code should stay in server files.
- Client components should not directly import database code.
- Secrets must never be exposed to the browser.

For example, Cloudinary API secrets belong on the server only.

## 19. Uploading and Storing Images

The project uploads images to Cloudinary.

The flow:

```txt
User selects image
Form submits image
Server action receives file
Image uploads to Cloudinary
Cloudinary returns secure URL
URL is stored in SQLite
Post displays image from URL
```

Important environment variables:

```env
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```


## 20. Alternative Ways to Use Server Actions

Server actions can be used directly:

```js
<form action={createPost}>
```

They can also be bound with arguments:

```js
<form action={togglePostLikeStatus.bind(null, post.id)}>
```

This is useful when a form needs to submit extra data that is not typed by the user.

Example use case:

- Like button sends `post.id`.

## 21. Revalidating Data

Next.js caches server-rendered data.

After changing data, the cache may need to be refreshed.

Use:

```js
import { revalidatePath } from 'next/cache';
```

Example:

```js
revalidatePath('/', 'layout');
```

This tells Next.js to refresh cached data for the affected path.

Use revalidation after:

- Creating a post
- Updating a post
- Liking a post
- Deleting a post

## 22. Redirecting After a Mutation

After a successful post creation, the user can be redirected.

Example:

```js
import { redirect } from 'next/navigation';

redirect('/feed');
```

This is useful after form submissions so the user lands on the updated page.

## 23. Optimistic Updates

Optimistic updates update the UI immediately before the server confirms the change.

In this project, liking a post can be updated optimistically.

The idea:

```txt
User clicks like
UI updates immediately
Server action runs in background
Data is revalidated afterward
```

React hook:

```js
const [optimisticPosts, updateOptimisticPosts] = useOptimistic(
  posts,
  (prevPosts, updatedPostId) => {
    const updatedPostIndex = prevPosts.findIndex(
      post => post.id === updatedPostId
    );

    if (updatedPostIndex === -1) {
      return prevPosts;
    }

    const updatedPost = { ...prevPosts[updatedPostIndex] };
    updatedPost.likes = updatedPost.likes + (updatedPost.isLiked ? -1 : 1);
    updatedPost.isLiked = !updatedPost.isLiked;

    const newPosts = [...prevPosts];
    newPosts[updatedPostIndex] = updatedPost;

    return newPosts;
  }
);
```

Benefits:

- Faster-feeling UI.
- Better user experience.
- No need to wait for the server before showing feedback.

Risk:

- If the server action fails, the UI may temporarily show the wrong state.

## 24. Caching Differences: Development vs Production

Caching behaves differently in development and production.

In development:

- Next.js often refreshes more aggressively.
- Some caching behavior may feel disabled.
- You may not notice stale data problems.

In production:

- Caching matters more.
- Static rendering and cached data can persist.
- Mutations often require explicit revalidation.

That is why `revalidatePath()` is important.



## 25. Final Mental Model

This project combines three major Next.js ideas:

### Reading Data

Use server components and database helper functions.

```txt
Page -> lib/posts.js -> SQLite
```

### Changing Data

Use server actions.

```txt
Form -> Server Action -> Database / Cloudinary
```

### Keeping UI Fresh

Use:

- `loading.js`
- `Suspense`
- `useFormStatus`
- `useFormState`
- `revalidatePath`
- `useOptimistic`

