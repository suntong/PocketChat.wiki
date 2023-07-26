
### What are allowed characters in cookies?

https://stackoverflow.com/questions/1969232/what-are-allowed-characters-in-cookies

> What are the allowed characters in both cookie name and value?

> Reason I'm asking is that I've recently hit some strange behavior with cookies that have - in their name and I'm just wondering if it's something browser specific or if my code is faulty.

According to the ancient Netscape [cookie_spec](http://curl.haxx.se/rfc/cookie_spec.html) the entire `NAME=VALUE` string is:

> a sequence of characters excluding semi-colon, comma and white space.

So `-` should work, and it does seem to be OK in browsers I've got here; where are you having trouble with it?

By implication of the above:

- `=` is legal to include, but potentially ambiguous. Browsers always split the name and value on the first `=` symbol in the string, so in practice you can put an `=` symbol in the VALUE but not the NAME.

What isn't mentioned, because Netscape were terrible at writing specs, but seems to be consistently supported by browsers:

- either the NAME or the VALUE may be empty strings

- if there is no `=` symbol in the string at all, browsers treat it as the cookie with the empty-string name, ie `Set-Cookie: foo` is the same as `Set-Cookie: =foo`.

- when browsers output a cookie with an empty name, they omit the equals sign. So `Set-Cookie: =bar` begets `Cookie: bar`.

- commas and spaces in names and values do actually seem to work, though spaces around the equals sign are trimmed

- control characters (`\x00` to `\x1F` plus `\x7F`) aren't allowed

What isn't mentioned and browsers are totally inconsistent about, is non-ASCII (Unicode) characters:

* in Opera and Google Chrome, they are encoded to Cookie headers with UTF-8;
* in IE, the machine's default code page is used (locale-specific and never UTF-8);
* Firefox (and other Mozilla-based browsers) use the low byte of each UTF-16 code point on its own (so ISO-8859-1 is OK but anything else is mangled);
* Safari simply refuses to send any cookie containing non-ASCII characters.

so in practice you cannot use non-ASCII characters in cookies at all. If you want to use Unicode, control codes or other arbitrary byte sequences, the cookie_spec demands you use an ad-hoc encoding scheme of your own choosing and suggest URL-encoding (as produced by JavaScript's `encodeURIComponent`) as a reasonable choice.

In terms of *actual* standards, there have been a few attempts to codify cookie behaviour but none thus far actually reflect the real world.

- [RFC 2109](http://www.ietf.org/rfc/rfc2109.txt) was an attempt to codify and fix the original Netscape cookie_spec. In this standard many more special characters are disallowed, as it uses [RFC 2616](http://www.ietf.org/rfc/rfc2616.txt) tokens (a `-` is *still* allowed there), and only the value may be specified in a quoted-string with other characters. No browser ever implemented the limitations, the special handling of quoted strings and escaping, or the new features in this spec.

- [RFC 2965](http://www.ietf.org/rfc/rfc2965.txt) was another go at it, tidying up 2109 and adding more features under a ‘version 2 cookies’ scheme. Nobody ever implemented any of that either. This spec has the same token-and-quoted-string limitations as the earlier version and it's just as much a load of nonsense.

- [RFC 6265](http://www.ietf.org/rfc/rfc6265.txt) is an HTML5-era attempt to clear up the historical mess. It still doesn't match reality exactly but it's much better then the earlier attempts—it is at least a proper subset of what browsers support, not introducing any syntax that is supposed to work but doesn't (like the previous quoted-string).

In 6265 the cookie name is still specified as an RFC 2616 `token`, which means you can pick from the alphanums plus:

    !#$%&'*+-.^_`|~

In the cookie value it formally bans the (filtered by browsers) control characters and (inconsistently-implemented) non-ASCII characters. It retains cookie_spec's prohibition on space, comma and semicolon, plus for compatibility with any poor idiots who actually implemented the earlier RFCs it also banned backslash and quotes, other than quotes wrapping the whole value (but in that case the quotes are still considered part of the value, not an encoding scheme). So that leaves you with the alphanums plus:

    !#$%&'()*+-./:<=>?@[]^_`{|}~

In the real world we are still using the original-and-worst Netscape cookie_spec, so code that consumes cookies should be prepared to encounter pretty much anything, but for code that produces cookies it is advisable to stick with the subset in RFC 6265.

Dec 28, 2009   
bobince

Here it is, **in as few words as possible**. Focus on characters that need no escaping: 

> For cookies:

    abdefghijklmnqrstuvxyzABDEFGHIJKLMNQRSTUVXYZ0123456789!#$%&'()*+-./:<>?@[]^_`{|}~

> For urls

    abdefghijklmnqrstuvxyzABDEFGHIJKLMNQRSTUVXYZ0123456789.-_~!$&'()*+,;=:@

> For cookies and urls ( intersection )
 
    abdefghijklmnqrstuvxyzABDEFGHIJKLMNQRSTUVXYZ0123456789!$&'()*+-.:@_~

That's how you answer. 

> Note that for cookies, the **=** has been removed because it is
> usually used to set the cookie value.

For urls this the = was kept. The intersection is obviously without. 

    var chars = "abdefghijklmnqrstuvxyz"; chars += chars.toUpperCase() + "0123456789" + "!$&'()*+-.:@_~";

**Turns out escaping still occuring and unexpected happening, especially in a Java cookie environment where the cookie is wrapped with double quotes if it encounters the last characters.** 

So to be safe, just use A-Za-z1-9. That's what I am going to do. 

Aug 6, 2017  
mjs


https://stackoverflow.com/a/1969287/2125837

There are 2 versions of cookies specifications
1. Version 0 cookies aka Netscape cookies,
2. Version 1 aka RFC 2965 cookies
In version 0 The name and value part of cookies are sequences of characters, excluding the semicolon, comma, equals sign, and whitespace, if not used with double quotes
version 1 is a lot more complicated you can check it here
In this version specs for name value part is almost same except name can not start with $ sign


Newer [rfc6265][1] published in April 2011:

    cookie-header = "Cookie:" OWS cookie-string OWS
    cookie-string = cookie-pair *( ";" SP cookie-pair )
    cookie-pair  = cookie-name "=" cookie-value
    cookie-value = *cookie-octet / ( DQUOTE *cookie-octet DQUOTE )

    cookie-octet = %x21 / %x23-2B / %x2D-3A / %x3C-5B / %x5D-7E
                       ; US-ASCII characters excluding CTLs,
                       ; whitespace DQUOTE, comma, semicolon,
                       ; and backslash

If you look to **@bobince** answer you see that newer restrictions are more strict.

  [1]: https://www.rfc-editor.org/rfc/rfc6265

Jul 24, 2014  
gavenkoa


### How to safely store Unicode characters in cookies?

https://stackoverflow.com/questions/28507778/how-to-safely-store-unicode-characters-in-cookies

> I'm using cookies to display some data in a search page but my cookies are garbling the values when using Unicode characters. When I debug the site, it shows the right value in code when setting it, but after I perform a request with jQuery, the value comes up with the wrong characters.
> 
> How can I safely store Unicode characters in cookies?

See https://stackoverflow.com/questions/4901633/how-to-store-other-languages-unicode-in-cookies-and-get-it-back-again, https://stackoverflow.com/questions/2875313/unicode-cookie-value, https://stackoverflow.com/questions/5423223/how-to-send-non-english-unicode-string-using-http-header and https://stackoverflow.com/questions/1969232/allowed-characters-in-cookies for an explanation why you need to encode cookie values. 

In short: Unicode characters in headers (in which cookies are sent) are supported by most browsers, but not all. Some browsers interpret the Unicode bytes as ASCII, resulting in [Mojibake](http://en.wikipedia.org/wiki/Mojibake). 

jQuery also seems to play a role according to some of the linked questions, but I cannot reproduce that. 

Therefore to safely store Unicode characters (or rather any non-ASCII or control characters) across all browsers, you need to encode the characters. This can be implemented through, for example, base64 and percent-encoding. 

### Set Cookie with sanitized value

https://stackoverflow.com/questions/11231731/set-cookie-with-javascript-and-sanitize-value

> I need to set a cookie with javascript which I'm doing this with the following command:

> `document.cookie = name+"="+value;`
> 
> My problem is that value is a string, which can contain any unicode-character.
> 
> Is there a function which automatically replaces special characters (like ;) - and if not, which characters are forbidden?

You should use [`window.escape`][1].
> The escape() method converts special characters (any characters that are not regular text or numbers) into hexadecimal characters, which is especially necessary for setting the values of cookies. Also useful when passing name=value pairs in the URL of a GET request, or an AJAX GET/POST request.

It also has [`window.unescape`][2] counterpart.

I have now a further problem: The size of my Cookie is >4kB --> I can't store it (This functions expands the content dramatically) – 
[maja](https://stackoverflow.com/users/2224996/maja)
 [Jun 27, 2012](https://stackoverflow.com/questions/11231731/set-cookie-with-javascript-and-sanitize-value#comment14755747_11231789)

You could, for instance, get base64 of your values instead before putting them in a cookie - should take less space than encode result. See [stackoverflow.com/questions/246801/…](http://stackoverflow.com/questions/246801/how-can-you-encode-to-base64-using-javascript#246813) – 
[Li0liQ](https://stackoverflow.com/users/186710/li0liq)
 [Jun 27, 2012](https://stackoverflow.com/questions/11231731/set-cookie-with-javascript-and-sanitize-value#comment14756752_11231789)


**Upd.**
It may make some sense to use [base64][3] encoding/decoding prior to escaping in order not to suffer that much from unicode characters expenditure by `window.encode`.


  [1]: https://developer.mozilla.org/en/DOM/window.escape
  [2]: https://developer.mozilla.org/en/DOM/window.unescape
  [3]: https://stackoverflow.com/questions/246801/how-can-you-encode-to-base64-using-javascript#246813

Jun 27, 2012  
Li0liQ

Browsers limit cookies to 4 kB.  If you need to store more than 4 kB on the client, you should use [local storage](https://stackoverflow.com/a/4695652/201952).

Jun 27, 2012  
josh3736
