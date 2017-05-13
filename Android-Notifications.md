# Sending Android Notifications
You can use PushPrime PHP SDK to easily send push notifications to your [PushPrime](https://pushprime.com) powered android application. In our getting started guide, we used our WebOptions class to define parameters for web. Similarly AndroidOptions class can be used to define parameters for a notification targeted towards Android Applications.

```php
$androidOption = new \PushPrime\Models\AndroidOptions(
    "https://pushprime.com/assets/websites/default/original.png",
    "com.pushprime.TestActivity",
    "https://pushprime.com/assets/hero.png",
    "notify.mp3",
    array(
        new \PushPrime\Models\AndroidActionButton("Awesome Button", "awesome_icon", "com.pushprime.TestActivity") 
    )
);


$notification = new \PushPrime\Models\Notification();
$notification->setTitle("Awesome New Offer!!!");
$notification->setMessage("Signup now and receive 50% off on your next order");
$notification->setOptions([$androidOption]);

$pushprime->sendNotification($notification);
```
WebOptions class can be used to define parameters for a notification targeted towards Android apps, you can learn about all available options [here](https://github.com/pushprime/PushPrime-PHP-SDK/blob/master/src/Models/AndroidOptions.php) 