If you want to include own headers you can place `custom_http_headers` in your config:

    ....
    feeds:
      - url: https://example.com/feed/
        template: "dot com: {title} {url}"
        custom_http_headers: 'header1: value1, header2: value2'