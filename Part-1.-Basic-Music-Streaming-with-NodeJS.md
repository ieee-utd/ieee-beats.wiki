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

But wait - why does the browser not recognize this file and begin playing immediately? **Headers**. Look at the table [here](https://en.wikipedia.org/wiki/List_of_HTTP_header_fields) for information about the `Content-Type` header necessary to tell the browser what type the response is.