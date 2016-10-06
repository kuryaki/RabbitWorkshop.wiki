## Exercise 1 - send user analytics on register/login/emails

Basic routing and Pub/Sub

**I. Build the service analytics**

1. Make a copy of mailer named analytics
2. Add a listener to the queue to listen on ready event

  ```javascript
  consumer.on('ready', () => {
    console.log('Analytics service up and ready');
  });
  ```
3. Change the name of the queue to `user analytics`
4. Replace key to keys for `'register.user', 'login.user', 'email.user'`
  
  ```javascript
    const consumer = exchange.queue({ keys: ['register.user', 'login.user', 'email.user'], name: 'user analytics' });
  ```
5. Change the consumer to print a different message, ie. `send analytics to..`
6. Make a register

**II. Detect which key is being used**

The consumer receives 4 parameters:

* message: the actual message sent
* ack: the callback to let the broker know the job was processed
* nack: the callback to let the broker know the job was discarded (we will see this later)
* metadata: some extra data that include among many thins the `routingKey`

Print which key is being used

```javascript
consumer.consume((data, ack, nack, metadata) => {
  console.log(`processing user analytics for ${metadata.fields.routingKey}:`, data);
  ack();
});
```

this routing key can be used to apply logic to the data received

**III. Sink messages in a single place**

Publish from user login and also from the mailer service once it have "sent the email"**

```javascript
router.post('/login', passport.authenticate('local'), (req, res) => {
    exchange.publish(req.user, { key: 'login.user' });
    return res.redirect('/');
});
```

Try Register and Login again

**IV. Change multiple keys to wildcards**

```
const consumer = exchange.queue({ keys: ['*.user'], name: 'user analytics' });
```

Remove the queue using the dashboard and then change and relaunch the service

Try Register and Login again

**V. Make queue exclusive instead of durable**

```
const consumer = exchange.queue({ keys: ['*.user'], exclusive: true });
```

Remove the queue using the dashboard and then change and relaunch the service

Try Register and Login again

Stop the service

Try Register and Login again

Check the dashboard

Try to launch another instance of the service