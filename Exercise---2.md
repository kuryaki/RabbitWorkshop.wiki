## Exercise 2 - Users service

Basic RPC 

Note in order for the app to work we need to do it for all the user methods

**I. Create a users service**

1. Create a new folder/service called users
2. Add the basic Rabbit exchange connection
3. Copy the methods in the existing `/app/models/user` into the new service
4. Make a consumer for each method and name/key it like so, 
5. Encapsule response in a single object containing `error` and `response`

```javascript
exchange
  .queue({ key: 'user.findOneOrCreate', name: 'user.findOneOrCreate' })
  .on('ready', () => console.log('user.findOneOrCreate ready'))
  .consume((data, cb) => {
    Users[data.email] = data.user;
    cb({ error: null, response: Users[data.email] });
  });
```
^^ __users service__

Note that we receive a single object in the call so we need to make the proper changes 

**II. Change Users model to do RPC**

1. Add basic Rabbit and exchange connection to `/app/models/user`
2. Replace each method with a publish to the corresponding **Remote** call ie. `users.findOneOrCreate`
3. Encapsule publish parameters in a single object
4. Add a reply parameter that is a function that will be called with the response of the service
5. Process response that comes in the format `{ error, response }`

```javascript
  findOneOrCreate(email, user, cb) {
    exchange.publish({ email, user }, {
      key: 'user.findOneOrCreate',
      reply: (data) => {
        cb(data.error, data.response);
      }
    });
  }
```
^^ __users model__

Try a Register/Login flow

Stop the service and do a Register, check dashboard, then start the service

What happened to flow?

Make the service crash ie, `console.log(boom)`

What happened to explicit errors?

**Bonus Points**

Make the users persist to a DB and change the service without restarting the app