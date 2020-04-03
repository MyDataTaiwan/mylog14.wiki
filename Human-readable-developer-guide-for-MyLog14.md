# Before starting to contribute

Thank you for your interest in MyLog14.

May we make a better world together by helping everyone to own their own data!

## Branching policy

Basically we follow [Git Flow](https://nvie.com/posts/a-successful-git-branching-model/).

## Open issues for...

1. Bug report

2. Feature request

3. Asking for help



# Architecture

The project is based on Ionic 5 + Capacitor + Angular 8.


# Code structure

For the outermost project structure, see [Angular File Structure](https://angular.io/guide/file-structure) and Ionic 5 or Capacitor docs for ionic/capacitor specific files.

The source code structure in `src/app` looks like:

```
app
- core
  - components
  - interfaces
  - pages
  - services
- category
  - category-overview
  - category-bt
  - category-symptoms
  - category-location
  - category-pending
- daily
  - daily-overview
  - daily-detail
    - daily-detail-upper
    - daily-detail-symptoms
    - daily-detail-photos
- tabs
  - tab-data
  - tab-taiwan
```

`core` is for singleton services and shared interfaces/components/pages.

`category` and `daily` are named after features (and to separate the two main flow of tab-data).



## Create a new feature

### Page

If you want to add a new page called `category-food` for a new category type in the category page:

```
$ ionic g page category/category-food
```

### Component

If you want to add a new component called `category-footer` in the category page.

```
$ ionic g component category/category-footer
$ ionic g module category/category-footer
```

In the `category-footer.module.ts`, add:

```
...
declarations: [
    CategoryComponent,
  ],
...
```

and 

```
exports: [
    CategoryFooterComponent,
  ]
```

Then import `CategoryFooterModule` in the module where you want to use this component.

For components to be shared across many page modules, you can:

1. Generate the component inside `core/components`
2. Declare & export the component in `core/core.module.ts`
3. Make sure `CoreModule` is imported in the page modules where the component is used.