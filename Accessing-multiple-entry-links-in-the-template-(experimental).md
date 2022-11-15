If you want to exclude some titles you can place ignoretitle in your config:

    ....
    feeds:
      - url: https://example.com/feed/
        template: "dot com: {title} {links[0].href} {links[1].href}"