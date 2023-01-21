In this next section, we will take a closer look at one of Rust's most important features: ownership.

In Rust, every value has an owner and there can only be one owner at a time. When the owner goes out of scope, the value is dropped. This ensures that resources are freed up correctly and prevents common programming errors such as double free and use-after-free.

Here's an example of ownership in action:

````
```
fn main() {
    let x = String::from("hello");
    let y = x;

    println!("x: {}", x);
}

```
````