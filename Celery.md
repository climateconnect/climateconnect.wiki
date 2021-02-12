Lightweight wiki outlining some use cases for Celery to asynchronously handle tasks and distribute work across threads and machines. 

## Use cases

1. Adding a user to the newsletter subscription list on sign up
1. Spawning async task on Signup to send Email verification to our users. Right now we are calling all methods synchronous in the API.
1. Spawning async tasks to send any type of notification E-Mails (and in the future possibly desktop notifications) to users
1. Sending users a weekly recap of what they missed ("You still have 4 unread messages")
1. Sending web push notifications to offline users. (This is debatable)
1. We can also leverage Celery for cron jobs (i.e. Periodic tasks)
1. We can use Celery for queuing mechanism (Like: AWS Simple Queue Service)

## Related

- https://github.com/climateconnect/climateconnect/issues/419
- https://github.com/climateconnect/climateconnect/pull/455