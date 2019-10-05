First, Download [tj/connect-redis](https://github.com/tj/connect-redis).

Assign all users to their own room based on a session ID
We do this because every browser tab that user opens will belong to them so they'll only receive updates.
Later, when a user logs in, we can assign them to a room based on their 'user id'.
When they log in across multiple devices with different IP addresses, all devices will receive updates.

```
  const websocket = require('socket.io')(app.get('server'), {
    transports: process.env.transports
  })
  websocket.setMaxListeners(0)
  websocket.adapter(require('socket.io-redis')({
    host: process.env.redis_host,
    port: process.env.redis_port,
    key: 'socket_io',
    db: 2
  }))

  websocket.use((socket, next) => {
    app.get('session')(socket.request, socket.request.res || {}, next)
  })

  websocket.on('connection', socket => {
    var sess = socket.request.session
    socket.use((packet, next) => {
      if(!socket.rooms[sess.id]) {
        socket.join(sess.id, () => {
          websocket.of('/').adapter.remoteJoin(socket.id, sess.id, err => {
            delete socket.rooms[socket.id]
            next()
          })
        })
      }
    })  
    socket.on('disconnecting', () => {
      websocket.of('/').adapter.remoteDisconnect(sess.id, true, err => {
        delete socket.rooms[sess.id]
        socket.removeAllListeners()
      })
    })
  })
```