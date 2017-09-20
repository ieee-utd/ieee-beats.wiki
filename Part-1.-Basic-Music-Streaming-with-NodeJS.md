### Verify that API and UI are working

1. Go to `localhost:8000` in your web browser. Make sure you see the "IEEE Beats" text on the webpage.
1. Go to `localhost:5000/api` in your web browser. Make sure you see welcome text.

### Step 1

Let's make sure we can make changes to the API and see those changes on `localhost:5000/api`.

Currently, `api/routes/index.js` should look like this:

``` js
//...

router.get('/', (req, res) => {
  //Send some witty plaintext
  res.send("Welcome to the IEEE Beatz API! If you're seeing this, NodeJS is working. :)");
});

//...
```

Let's change it to say this:

`Welcome to [Insert Your Name Here]'s Beats!`

To view your change:

1. Press Ctrl+C on the terminal Window that is running the NodeJS API
2. Rerun `node app.js` (in the same window). (This is like a server restart.)
3. Refresh the browser at `localhost:5000/api`.

<details><summary>Possible Solution</summary>

``` js
//...

router.get('/', (req, res) => {
  //Send some witty plaintext
  res.send("Welcome to [Insert Your Name Here]'s Beats!");
});

//...
```
</details>

We can send entire HTML pages using `res.send()`, or simple text just as above. Take a look at `res.send()`'s [documentation (ExpressJS)](https://expressjs.com/en/4x/api.html#res) for more information.

### Step 2

Now, we will create a new request. Create an empty `GET` request at `localhost:5000/api/stream`.

<details><summary>Possible Solution</summary>

``` js
//...

router.get('/', (req, res) => {
  //...
});

router.get('/stream', (req, res) => {
  //it's empty! 
});

//...
```

</details>

If we refresh NodeJS and try to go to `localhost:5000/api/stream`, the browser will hang (assuming our request truly is empty). What's happening?

### Brief: How REST Works

- Request and response:

![asdf](http://www.alliedc.com/wp-content/uploads/2014/10/web-service-message-formats-1.png)

- What a request/response look like:

![asdf](https://s3.amazonaws.com/cdn.freshdesk.com/data/helpdesk/attachments/production/1046558725/original/requestpacket.jpg?1477976118)

- REST Methods
  - GET: Just *GETs* information. No body is allowed.
  - POST: Like a postman gives you mail, *POST* requests give information and also receive. Body is required.
  - Others, like DELETE, PUT, etc. are similar but have varying restrictions

### Step 3

Next, we will send an entire audio file to the web browser. First, we will need to read the file using NodeJS's `fs.readFile()` ([documentation](https://nodejs.org/dist/latest-v6.x/docs/api/fs.html)). Then we, can send the data directly to the client.

``` js
router.get('/stream', (req, res) => {
 //read file
  const filename = "music/Train - Hey Soul Sister.mp3";
  fs.readFile(filename, (err, data) => {
    //send file
    res.send(data);
  });
});
```

But wait - why does the browser not recognize this file and begin playing immediately? **Headers**. Look at the table [here](https://en.wikipedia.org/wiki/List_of_HTTP_header_fields) for information about the headers allowed on a request. Which header tells the browser what type of data we are sending?

<details>
<summary>Answer</summary>
The `Content-Type` header. To send this header, we can use `res.set()` (in [Express JS Documentation](https://expressjs.com/en/4x/api.html#res)). Try it! (Hint: the most widely-supported media type of an mp3 is `audio/mpeg`, so we should set `Content-Type` to `audio.mpeg` before sent the request.)
</details>

<details>
<summary>Possible Solution</summary>

``` js
router.get('/stream', (req, res) => {
  //read file
  const filename = "music/Train - Hey Soul Sister.mp3";
  fs.readFile(filename, (err, data) => {
    //we need to tell the browser that this is an mp3
    res.set({
      "Content-Type": "audio/mpeg" //MIME Type
    });
    //send file
    res.send(data);
  });
});
```

</details>

If we go to `localhost:5000/api/stream`, music plays! :+1:

### Step 4

We will now optimize sending this media file by using a **stream** instead. `fs.readFile` is **inefficient** because it *must read the entire file* before sending it. However, streams *send the file as it is being read*.

Try replacing `fs.readFile` with [`fs.createReadStream`](https://nodejs.org/dist/latest-v6.x/docs/api/fs.html#fs_fs_createreadstream_path_options). Here's what the code should look like:

``` js
router.get('/stream', (req, res) => {
  //create stream
  const filename = "music/Train - Hey Soul Sister.mp3";
  var stream = fs.createReadStream(filename);
  //set headers - we also replaced res.set with res.writeHead (more efficient)
  res.writeHead(200, {
    "Content-Type": "audio/mpeg"
  });
  //pipe the stream to the response
  stream.pipe(res);
});
```

However, there's a downside of using streams. Try the code above. Notice that the web browser can't identify how long the song is. This is because the stream only reads as much of the file as the browser requests. In order to allow scrolling through the song, we will need to tell the browser how long the file is. This is done with the `Content-Length` header.

First, use `[fs.stat](https://nodejs.org/dist/latest-v6.x/docs/api/fs.html#fs_fs_stat_path_callback)` (result: [`fs.Stats`](https://nodejs.org/dist/latest-v6.x/docs/api/fs.html#fs_class_fs_stats)) to get the length of the file (in bytes).

<details>
<summary>Possible Solution</summary>

``` js
router.get('/stream', (req, res) => {
  //read file
  const filename = "music/Train - Hey Soul Sister.mp3";
  fs.stat(filename, (err, stats) => {
    var length = stats.size;
    var stream = fs.createReadStream(filename);
    //set headers
    res.writeHead(200, {
      "Content-Type": "audio/mpeg"
    });
    //pipe the stream to the response
    stream.pipe(res);
  });
});
```

</details>

Finally, set the `Content-Length` header to the file length.

<details>
<summary>Possible Solution</summary>

``` js
router.get('/stream', (req, res) => {
  //read file
  const filename = "music/Train - Hey Soul Sister.mp3";
  fs.stat(filename, (err, stats) => {
    var length = stats.size;
    var stream = fs.createReadStream(filename);
    //set headers
    res.writeHead(200, {
      "Content-Type": "audio/mpeg",
      "Content-Length": stat.size
    })
    //pipe the stream to the response
    stream.pipe(res);
  });
});
```

</details>

Try it! You should be able to scroll through the file now. :smile: 

<details>
<summary>All Code So Far</summary>

``` js
/** This file contains all of the API calls **/

//ExpressJS allows us to create REST APIs easily
const express = require('express');
//Here's the ExpressJS router
const router = express.Router();
//This is required to read the filesystem
const fs = require('fs');

/** A test request!
    GET /api
**/
router.get('/', (req, res) => {
  //Send some witty plaintext
  res.send("Welcome to Arthur Pachachura's Beats!");
});

router.get('/stream', (req, res) => {
  //read file
  const filename = "music/Train - Hey Soul Sister.mp3";
  fs.stat(filename, (err, stats) => {
    var length = stats.size;
    var stream = fs.createReadStream(filename);
    //set headers
    res.writeHead(200, {
      "Content-Type": "audio/mpeg",
      "Content-Length": length
    });
    //pipe the stream to the response
    stream.pipe(res);
  });
});

module.exports = router;

```

</details>

### Step 5

Finally, we will become a true streaming service. Currently, the server still sends the entire file (although maybe not all at once). If we're skipping songs, this is highly inefficient. Instead, we will use a method called **chunking** in which we, if the browser requests it, send small parts of the file at once. The browser can request **chunked mode** by the `Range` header. If the header is set, the browser is asking for a range of bytes (like `123520-162516`) instead of the whole file.

First, we will need to check if the `Range` header is present.

``` js
router.get('/stream', (req, res) => {
  //read file
  const filename = "music/Train - Hey Soul Sister.mp3";
  fs.stat(filename, (err, stats) => {
    var length = stats.size;
    if (req.headers['range']) {
      //Chunked mode
      
    } else {
      //Regular mode
      //set headers
      res.writeHead(200, {
        "Content-Type": "audio/mpeg",
        "Content-Length": length
      });
      //create and pipe a stream to the response
      fs.createReadStream(filename).pipe(res);
    }
  });
});
```
