# API

> Base: `/api`

## Upload URL
- `POST /api/upload-url`
- req: `{ fileName, fileType }`
- res: `{ url, publicUrl }`

## Posts
- `POST /api/posts`
- `GET  /api/feed?cursor=&limit=20`
- `GET  /api/posts/[postId]`
- `POST /api/posts/[postId]/like`
- `POST /api/posts/[postId]/comment`

## Product
- `GET  /api/products/[productId]` -> `{ ...product, links: ProductLink[] }`

## Affiliate
- `POST /api/affiliate/click` -> 302 redirect (로그 기록 후 이동)

### DTOs (요약)
```ts
type PostCardDTO = {
  id: string;
  author: { id: string; nickname: string; avatarUrl?: string };
  coverImage: { url: string; w: number; h: number };
  likeCount: number;
  commentCount: number;
  createdAt: string;
};
```
