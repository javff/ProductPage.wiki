### JJUButton

This UIComponents represent a button with standard look and feel. 

<img src="https://user-images.githubusercontent.com/18092648/147785806-84e09eff-954e-4134-98aa-bb7cc88b1865.png" width="200" height="400" />

### Basic Example

```
struct ContentView: View {

    var body: some View {

      JJUIButton(text: "Primary",
                 icon: nil,
                 configuration: config,
                 state: $buttonState) { }
   }
}
```

### With Icon

```
struct ContentView: View {

    var body: some View {

       JJUIButton(
                        text: "Icon Left",
                        icon: AppButtonIcon(position: .left, name: "star.fill"),
                        configuration: .init(size: .large, type: .primary),
                        state: $buttonState
                    ) { }
                    
                    JJUIButton(
                        text: "Icon Right",
                        icon: AppButtonIcon(position: .right, name: "star.fill"),
                        configuration: .init(size: .large, type: .secondary),
                        state: $buttonState
                    ) { }
   }
}
```

### Change state (WIP)


