The normal embed code for LibChat unfortunately won't work in Primo. Instead we need to include the libchat URL into a script in the custom.js file, which is part of the Customization package.
 
Your starting point is the embed code for your preferred LibChat queue... 

```
<script src="https://libanswers.lib.miamioh.edu/load_chat.php?hash=b81f60084589f2d6a37b0cf4420a7a9d11eb67b362a45685ae5b79b41005310d" async></script>
```

Extract just the server and hash part of the URL, such as...

```
libanswers.lib.miamioh.edu/load_chat.php?hash=b81f60084589f2d6a37b0cf4420a7a9d11eb67b362a45685ae5b79b41005310d
```

We take the URL and insert it into this JS the custom.js file

Here's the file path: **Primo View folder > assets > js > custom.js**

```

(function () {
  ('use strict');
  ('use strict');

  // Adds the chat button
  (function () {
    var lc = document.createElement('script');
    lc.type = 'text/javascript';
    lc.async = 'true';
    lc.src =
      ('https:' == document.location.protocol ? 'https://' : 'http://') +
      'libanswers.lib.miamioh.edu/load_chat.php?hash=b81f60084589f2d6a37b0cf4420a7a9d11eb67b362a45685ae5b79b41005310d'; // URL here!
    var s = document.getElementsByTagName('script')[0];
    s.parentNode.insertBefore(lc, s);
  })();
  // End the chat button 
})();

```

