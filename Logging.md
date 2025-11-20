## Logging strategy
The logs check to test for user input and to see if they correctly entered the right information. It was also used to test if the course datas was successfully retrieved and if there were bugs or errors that occurred. 

## Logging framework
The logging framework that we chose is Winston. It provides a simple way to create logs at all levels (error, warn, info, http, verbose, debug, silly) in our project that uses NextJs.

## Logging console
The logging console that we chose was Sentry. It was a free source for us to use that provided allowed us to transport the logs that was created in Winston to be displayed. 

### Permalink to CI
https://github.com/CSCI-40500-Fall-2025/project-project-7/blob/6de49cdf442212312a75a48c1617a3e504bf8c3f/.github/workflows/node.js.yml

### Permalinks to logging statements
https://github.com/CSCI-40500-Fall-2025/project-project-7/blob/6a72d145d5bb7fc1ad2b462958f8d9e5c37bd047/src/app/usercredentials/signup/page.tsx
https://github.com/CSCI-40500-Fall-2025/project-project-7/blob/6a72d145d5bb7fc1ad2b462958f8d9e5c37bd047/src/app/usercredentials/signup/inputValidation.tsx
https://github.com/CSCI-40500-Fall-2025/project-project-7/blob/6a72d145d5bb7fc1ad2b462958f8d9e5c37bd047/src/app/usercredentials/login/page.tsx
https://github.com/CSCI-40500-Fall-2025/project-project-7/blob/6a72d145d5bb7fc1ad2b462958f8d9e5c37bd047/src/app/courseLesson/page.tsx

### URL of logging console
https://huntercollege.sentry.io/insights/projects/javascript-nextjs/?cursor=1%3A0%3A0&issuesType=all&page=1&project=4510393761595392
