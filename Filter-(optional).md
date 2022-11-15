If you want to exclude some titles you can place ignoretitle in your config:

    ....
    feeds:
      - url: https://example.com/feed/
        template: "dot com: {title} {url}"
        ignoretitle: 'value1, value2'