Rust is now in both the linux kernel and windows, which shows that rust can and is being used to write parts of large scale operating systems

# Cargo

Using cargo with rust allows us to easily change configurations, build projects and install dependencies.

# Rustup

Rustup allows us to easily install and change versions of rust and rust tools.

# Safety

"70% of Microsoft security vulnerabilities stem from memory errors"

"At the present time, memory errors are one of the most used loopholes for hackers"

In rust to do most unsafe things you need to use the unsafe keyword: unsafe { unsafe thing }

Rust fixes Use after free or double free errors by using a borrow checker to automatically insert drop() calls
and Rust prevents buffer overflow attacks by panicking on overflow.

This is why rust is an amazing language for OS development because you have to do something really really stupid to create a memory vulnerability whilst outside of an unsafe block.

# Why not C ?????

Don't get mad C is a fast and reliable language especially for OS development and high speed applications but it is outdated and if I had to choose C++ or Rust its an obvious choice Rust just brings so many features to make developers lives more easier.