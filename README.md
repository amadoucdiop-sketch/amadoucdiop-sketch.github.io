# Keye Community

A static community prototype for GitHub Pages with locally stored demo accounts, profile pictures and profiles, developer status, project sharing, developer news, discussions, events, following, inbox alerts, and community guidelines.

## Try it

Open the published site and choose **Join** to create a demo account. Add a profile picture and bio from **My profile**. Enable **Make developer** to publish developer news. Projects can be removed by their owner or a developer. Content IDs use the `USR`, `PRJ`, `NWS`, `DSC`, `EVT`, `MSG`, and `ALT` prefixes.

## Important limitations

This is a front-end-only GitHub Pages demo. Accounts, content, follows, and messages are stored in the browser's `localStorage`; they are not shared across browsers or devices and there is no server-side authentication, authorization, file storage, or moderation. Passwords are hashed in the browser, but this is not a secure production account system. Do not reuse a real password or submit sensitive information. A production community needs a backend, secure auth, authorization checks, persistent uploads, and moderation/reporting tools.
