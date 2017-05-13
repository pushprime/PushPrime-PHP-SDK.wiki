# PushPrime PHP SDK

## Downloading 
PushPrime PHP SDK can be installed with [Composer](https://getcomposer.org/). Run this command:

```sh
composer require pushprime/php-sdk
```
Additionally you can choose to simply copy the files into your project.

## Initialization

In order to utilize different SDK methods, you have to first obtain an API key from your dashboard.

![](https://pushprime-cdn.com/assets/wiki/ios_1.png)

After generating an API key, you can initialize the SDK with following method.

```php
$pushprime = new \PushPrime\PushPrime("Your API Key Here");
```
## Sending Basic Notification

```php
$webOption = new \PushPrime\Models\WebOptions();
$webOption->icon = "https://pushprime.com/assets/websites/default/original.png";
$webOption->url = "https://pushprime.com";

$notification = new \PushPrime\Models\Notification();
$notification->setTitle("Awesome New Offer!!!");
$notification->setMessage("Signup now and receive 50% off on your next order");
$notification->setOptions([$webOption]);

$pushprime->sendNotification($notification);
```
WebOptions class can be used to define parameters for a notification targeted towards web browsers, you can learn about all available options [here](https://github.com/pushprime/PushPrime-PHP-SDK/blob/master/src/Models/WebOptions.php) 