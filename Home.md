Welcome to the RNSwipeButton wiki!
![](https://udaysravank.github.io/RNSwipeButton/rn-swipe-button.gif)
```
      <Text>React Native Swipe Button - Enabled</Text>
      <SwipeButton />
      <Text>React Native Swipe Button - Disabled</Text>
      <SwipeButton disabled={true} />
      <Text>React Native Swipe Button - With onSwipeSuccess callback</Text>
      <SwipeButton
        disabled={false}
        onSwipeSuccess={() => {
          ToastAndroid.showWithGravity(
            'Submitted successfully!',
            ToastAndroid.SHORT,
            ToastAndroid.CENTER,
          );
        }}
      />
```

![](https://udaysravank.github.io/RNSwipeButton/rn-swipe-button.png)
