## Global
#### sleep
```js
sleep(milliseconds);
```

The time interval for which execution is to be suspended, in milliseconds.

----
#### timestamp
```js
timestamp()
```
The timestamp() function returns a datetime value based on a date or datetime value, identical to new Date().getTime()


----
#### [alert](https://developer.mozilla.org/docs/Web/API/Window/alert)
#### [atob](https://developer.mozilla.org/docs/Web/API/Window/atob)
#### [btoa](https://developer.mozilla.org/docs/Web/API/Window/btoa)
#### [decodeURI](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/decodeURI)
#### [decodeURIComponent](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/decodeURIComponent)
#### [encodeURI](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/encodeURI)
#### [encodeURIComponent](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/encodeURIComponent)

---
#### [URL](https://developer.mozilla.org/docs/Web/API/URL/URL)
#### [console](https://developer.mozilla.org/docs/Web/API/console)
#### [JSON](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/JSON)

---
## DOM
DOM manipulation can only read content from the webpage and does not provide any functionality for making modifications.

[css selectors](https://developer.mozilla.org/docs/Web/CSS/CSS_selectors)
```js
//query elements
elements = $(css_selector);

//query all div elements
elements = $("div")

//query all div elememts under body
elements = $("div","body")
```

### Members:

#### length
```js
elements = $("div")
elements.length; //the length of div elements
```

#### eq
```js
elements = $("div")
elements.eq(0) //get an element from the elements by index
```

#### each
```js
/*
 * the each method is an iterative method.
 * It calls a provided callbackFn function once for each element in an array in ascending-index order.  
*/
elements = $("div");
result   = elements.each(function(i,element){
    //the result is undefined
});

result   = elements.each(function(i,element){
    //break the loop, the result is true
    return true;
});
```

#### css
```html
<span id="content" style="color:red"></span>
```

```js
//Get the corresponding computed style from an element.
color = $("#content").css("color")
```

#### attr
```html
<img src="img.png"/>
```
```js
//Get the corresponding attribute from an element.
src = $("img").attr("src");
```

#### prop
get property from a DOM object
```js
$("div").prop("dom_property")
```

```js
$("div").prop(function(name,value){
    if(name === "key"){
        return value;
    }
})
```

#### data
get data from a DOM dataset object
```js
$("div").data("dataset_property")
```
```js
$("div").data(function(name,value){
    if(name === "key"){
        return value;
    }
})
```

#### click
Click all elements
```js
$("button").click();
```

#### text
```html
<span id="aa">text</span>
```
```js
//Get the rendered text content of a element and its descendant.
src = $("#aa").text();
```


#### html
```html
<span id="aa"><span>text</span></span>
```
```js
//The html method returns a serialization of the nested child DOM elements within the element.
src = $("#aa").html();
```

#### parent
```html
<body>
    <span></span>
</body>
```
```js
//Get the parent element of the span.
element = $("span").parent()
```

#### children
```html
<body>
    <span>1</span>
    <span>2</span>
    <span>3</span>
</body>
```
```js
elements = $("body").children();
elements.each(function(i,element){
     console.log(element.text());
});
```


#### siblings
```html
<body>
    <span id="a">1</span>
    <span id="b">2</span>
    <span id="c">3</span>
</body>
```
```js
siblings = $("#a").siblings();
siblings.each(function(i,element){
     console.log(element.text());
});
```


#### next
```html
<body>
    <span id="a">1</span>
    <span id="b">2</span>
    <span id="c">3</span>
</body>
```
```js
$("#a").next(); //b
```


#### prev
```html
<body>
    <span id="a">1</span>
    <span id="b">2</span>
    <span id="c">3</span>
</body>
```
```js
$("#b").prev(); //a
```


#### val
Get the value of and element.

```html
<input value="123" />
```
```js
$("input").val(); //The value is "123"
```

---
## HTTP
Execute HTTP requests.

```js
http = HTTP(method,url,username = "",password = "")
http.options(opts = {})
http.request(post_data = null)
```
### Options:
```js

{
    //key: value, HTTP request headers
    headers: {
        referer:"http://xxxx"
    } 
}
```


### HTTP.get
```js
http = HTTP.get(url,options = {})
```

### HTTP.post
```js
http = HTTP.get(url,post_data,options = {})
```


### HTTP_Intermedia
```js
/*
 * The default XMLHttpRequest does not support cross-origin requests. 
 * However, you can override the HTTP_Intermedia function to forward the request to another program, such as background.js. 
 * Finally, you can execute the resolve_callback to submit the results. 
*/
TrashScript.perperties.HTTP_Intermedia = function(option,resolve_callback)
{
    //option.method;  request method: GET, POST....
    //option.url;     request url
    //option.data;    post data (string or object)
    //option.timeout, {timeout:5000}
    //option.headers, {referer:"xxxx"}
    
    resolve_callback({status:200,status_text:"text",headers:{},body:"response content"})
}
```

### Members:
```js
{
    method: String,
    url: String,
    request_headers: Object,
    options: function(options_object),
    request: function(post_data),
}
```

### Result:
```js
{
    status: Number,         //status code
    status_text: String,    //status text
    body: String,           //response body
    text: String,           //response text
    XML: String,            //formatted response xml
    JSON: String,           //formatted response JSON, or null

    header: function(name)  //response headers, if name is undefined, it returns all headers
}

```