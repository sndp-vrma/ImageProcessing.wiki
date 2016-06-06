# APIs

## Crop Image

  ```
  PUT /image/:id / cropImage 
  ```
* Request Data:
  
  
```javascript
{
    xCordinate: 0,
    yCordinate: 0,
    size: 12,
    width: 15,
    height: 15,
}
  ```
* Response Data:
```javascript
{
    statusCode:200
    message : "imageId has been updated successfully."
} 

  ```