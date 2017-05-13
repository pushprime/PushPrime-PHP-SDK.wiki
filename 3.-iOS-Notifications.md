# Sending iOS Notifications
You can use PushPrime PHP SDK to easily send push notifications to your [PushPrime](https://pushprime.com) powered iOS application. In our getting started guide, we used our WebOptions class to define parameters for web. Similarly iOSOptions class can be used to define parameters for a notification targeted towards iOS Applications.

```php
$iosOption = new \PushPrime\Models\iOSOptions(
    "notify.mp4", 
    "https://pushprime.com/assets/hero.png", 
    "actionButtons", 
    [new \PushPrime\Models\IOSActionButton("Yes!!!")]
);


$notification = new \PushPrime\Models\Notification();
$notification->setTitle("Awesome New Offer!!!");
$notification->setMessage("Signup now and receive 50% off on your next order");
$notification->setOptions([$androidOption]);

$pushprime->sendNotification($notification);
```
iOSOptions class can be used to define parameters for a notification targeted towards iOS apps, you can learn about all available options [here](https://github.com/pushprime/PushPrime-PHP-SDK/blob/master/src/Models/iOSOptions.php) 