### JJUButton

This UIComponents represent a button with standard look and feel. 

<img src="https://user-images.githubusercontent.com/18092648/147787489-82700a25-878c-43c1-9171-d2ba44126f02.png" width="400" height="800" />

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

### Change state

change the state property to see the changes updated automatically.

<img src="https://user-images.githubusercontent.com/18092648/147788280-1944c2b9-ab8f-42cb-8bcf-11377d1a7b23.gif" width="400" height="800" />

```
struct ButtonsPage: View {
    ....
    @State var isLoading = false
    ...

   var body: some View {
     VStack(spacing: 20) {
         HStack {
             Toggle(isOn: $isLoading) {
                  Text("Show Loading")
              }.onChange(of: isLoading) { newValue in
                 let newState: ButtonState = isLoading ? .loading : .idle
                  buttonState = newState
              }
          }
          .padding()
                
           HStack(spacing: 5) {
             JJUIButton(text: "Primary",
                        icon: nil,
                        configuration: .init(size: .large, type: .primary),
                        state: $buttonState
                    ) { }
            }
         }
  }
```
