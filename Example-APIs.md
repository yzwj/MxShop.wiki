APIs format:
```python
class Order(models.Model):
    goods_name = models.CharField(max_length=100, blank=True, default='')
    order_time = models.DateTimeField(auto_now_add=True)
    tags = models.ManyToManyField('Tag', related_name='orders', blank=True)
    user_name = models.ForeignKey('auth.User', related_name='orders', on_delete=models.CASCADE)
    class Meta:
        ordering = ('-pub_time',)
class Tag(models.Model):
    name = models.CharField(max_length=50)
db.createOrder(new_order)
return jsonify(new_order)
```

return JSON format:

```
{
        "success":True or False,
        "args":
        {
            #Something need to return to mobile APP, just like:
            "timestamp":19700101,
            "GPSInfo":[Longitude,Latitude],
            "userrole":admin,
            "lastlogintime":19700101,
            "adidentity":somestring,
            "others":others
        }
    }
```