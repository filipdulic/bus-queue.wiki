
code|algoritham
:-------------------------:|:-------------------------:
![](images/try_recv.png)|![](uml_diagrams/TryRecv.png)
![](images/broadcast.png)|![](uml_diagrams/Broadcast.png)

<!--{ "src/ring_buffer.rs" | match: "(.*fn broadcast[\s\S]*?\n    \})" 1 | code: rust }-->
```rust
    pub fn broadcast(&self, object: T) -> Result<(), SendError<T>> {
        if self.sub_count.get() == 0 {
            return Err(SendError(object));
        }
```
<!--{ end }-->

<!--{ "src/ring_buffer.rs" | match: "(.*fn try_recv[\s\S]*?\n    \})" 1 | code: rust }-->
<!--{ end }-->
