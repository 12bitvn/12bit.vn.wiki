## Cài đặt công cụ cần thiết
- Hugo
- Node.js
- Yarn (tùy chọn)

## Các bước viết một bài mới

1. Fork repo này về GitHub của các bạn.
2. Cài đặt các package cần thiết: `yarn install`
3. Gõ lệnh `hugo new articles/your-post-slug/index.md` trên terminal để tạo một bài viết mới. Sau khi gõ lệnh một file markdown sẽ được tạo ở đường dẫn `content/articles/your-post-slug/index.md`.

  Các bạn có thể tham khảo phần front matter bên dưới để định dạng cho bài viết của mình:

    ```
    ---
    title: Widget hiển thị số order trên Touchbar với BetterTouchTool
    description: Hướng dẫn tạo widget hiển thị số lượng order từ shopfiy lên touchbar
    date: 2019-03-08T14:13:39+07:00
    tags:
      - touchbar
      - golang
      - shopify
    images:
      - /articles/tao-widget-tren-touchbar/thumbnail.png
    authors:
      - vominh
    draft: false
    ---
    ```

  Phần authors sẽ liên kết bài viết tới tài khoản GitHub của bạn. Với ví dụ trên thì tài khoản github sẽ là:
```
https://github.com/vominh
```

4. Trong lúc viết bài các bạn hãy dùng `hugo serve` để xem những thay đổi.
5. Sau khi viết bài xong, các bạn hãy tạo Pull Request. Tụi mình sẽ review bài viết và có những feedback ngược lại nếu cần.

## Một vài lưu ý khác

**Shortcodes**

Trong lúc viết bài, các bạn có thể sử dụng shortcode của Hugo để bài viết trực quan hơn mà không phải viết HTML. Các bạn truy cập vào [trang shortcode của Hugo](https://gohugo.io/content-management/shortcodes/) để xem những shortcode được hỗ trợ. Ngoài những shortcode mặc định, tụi mình có tạo thêm khá nhiều shotcode. Các bạn có thể xem [tại đây](https://12bit.vn/pages/shortcodes.html)

**Hình ảnh**

Tất cả hình ảnh cho bài viết các bạn có thể đặt trong `content/articles/your-post-slug/images`. Và được gọi ra bài viết như sau:

```
![image title](/articles/your-post-slug/images/wonderful-pic.jpg)
```

**Hình đại diện cho bài viết**

Hình đại diện này được sử dụng cho việc hiển thị bài viết được share trên mạng xã hội. Nếu bạn tự thiết kế được thì quá tốt, nếu không thì có thể dùng tool [social-image-gen](https://github.com/12bitvn/social-image-gen) để tự generate ra hình dựa theo nội dung bài viết, ví dụ như hình bên dưới tụi mình đã dùng tool để tự tạo.

![thumbnail](https://user-images.githubusercontent.com/3280351/56181308-1c8d4980-6037-11e9-959b-fa59e91aaba6.png)