In this next section, we will take a closer look at one of Rust's most important features: ownership.

In Rust, every value has an owner and there can only be one owner at a time. When the owner goes out of scope, the value is dropped. This ensures that resources are freed up correctly and prevents common programming errors such as double free and use-after-free.

Here's an example of ownership in action:

````
fn main() {
    let x = String::from("hello");
    let y = x;

    println!("x: {}", x);
}

````

This code will not compile because we are trying to use x after it has been moved to y. This is because the ownership of the memory allocated for the string "hello" has been transferred from x to y.

To fix this, we can use a reference:

''''
fn main() {
    let x = String::from("hello");
    let y = &x;

    println!("x: {}", x);
    println!("y: {}", y);
}

''''
