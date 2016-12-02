
1. add Camera plugin from config.xml in Visual Studio
2. create basic camera demo using this code snippet

```javascript
navigator.camera.getPicture(onSuccess, onFail, { quality: 50});

function onSuccess(base64imageURI) {
    $('#myImage').attr("src", base64imageURI);
}

function onFail(message) {
    alert('Failed because: ' + message);
}
```
above code will show the image in `<img />` having `id=myImage`

3. To send the image to server use the ajax like following

```javascript
$("#sendBtn").on("click", function(){
    //copied from postman 
    var settings = {
      "async": true,
      "crossDomain": true,
      "url": "http://localhost:23398/api/Values",
      "method": "POST",
      "headers": {
        "content-type": "application/x-www-form-urlencoded",
        "cache-control": "no-cache",
      },   
      "data": {
        "empFirstName": "Parshwa",
        "empLastName": "Kapadia",
        "empDesignation": "Designation",
        "empLatLong": "1234567890",
        "empPassword": "abcd@1234",
        "empImage": $('#myImage').attr("src")
      }
    }

    $.ajax(settings).done(function (response) {
        console.log(response);
    }).fail(function(){
        alert("There was an error");
    });
});
```

This will send the data to the server.
basically what we did was captured an image and showed it to user in `<img />` tag then when user clicks on save button we used that `<img />`tag's data to send the image to server. in other parameters you should take value from input texts.
