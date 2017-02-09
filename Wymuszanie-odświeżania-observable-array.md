### Knockout - wymuszanie "odświeżenia" arraya:

```javascript
observableItem.valueHasMutated()
```

albo bardziej złożenie:
```javascript
self.refresh = function(){
    var data = self.array().slice(0);
    self.array([]);
    self.array(data);
};
```