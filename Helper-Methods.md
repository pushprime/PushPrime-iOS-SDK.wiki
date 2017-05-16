PushPrime iOS SDK lets you perform bunch of PushPrime features with ease, you can add users to segments and save custom data with our helper methods.

## Notification Callbacks
You can register callbacks to listen to incoming notifications and clicks on notifications.

```objc
[[PushPrime sharedHandler] setNotificationReceived:^(PushPrimeNotification *notification) {
        
}];
[[PushPrime sharedHandler] setNotificationClicked:^(PushPrimeNotification *notification, int button) {
        
}];
```
## Adding to Segment
```objc
[[PushPrime sharedHandler] setUserSegment:@"id of the segment"];
```
## Removing from Segment
```objc
[[PushPrime sharedHandler] removeUserSegment:@"1"];
```
## Set Custom Data
```objc
[[PushPrime sharedHandler] setCustomData:@{@"id" : @"1", @"age" : @"13"}];
```