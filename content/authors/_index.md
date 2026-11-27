---
# Profile pages (/authors/<slug>/) are published so the photo and name links on the Group cards work.
# The /authors/ list page itself stays unpublished.
build:
  render: never
cascade:
  build:
    render: always
    list: always
---
