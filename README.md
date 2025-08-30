
- local execution: `bundle exec jekyll serve`
- images are accessed via the baseurl (`notes`) by using `_includes`:

```html
    <img src="/assets/images/2025-08-30-hpl-wallet-fix/im1.jpg" alt="Description" style="max-width: 200px; height: auto;">
    
    to

    {% include image.html src="/assets/images/2025-08-30-hpl-wallet-fix/im1.jpg" alt="Description" style="max-width: 200px; height: auto;" %}
```

- similarly for the hyperlinks of the posts:

```html
- <a href="{{ post.url }}">{{ post.title }}</a>

to

- <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
```
