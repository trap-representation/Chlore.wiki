What Chlorine is and isn't
----

Chlorine is a stack-based, assembly-like language, which was initially built as a compilation target, but now is turning into more of a general purpose language that one can use for their everyday programming tasks.

#### Who should use Chlorine ####
If you're curious about Chlorine, that's great, but know that this language isn't made for everyone. Unless you're someone who's interested in concatenative languages, or are looking for a compilation target, this language is most likely *not* for you. Also, note that if you're expecting modern language features like automatic memory management, free safety checks, etc., you're probably going to be disappointed - Chlorine does *not* have and will *never* have any of those "features".

#### What Chlorine is made for ####
Chlorine aims to be fast and lightweight, and follows a spec-first approach for the design of the language. It is meant to be a compilation target, but can be used for about anything you use modern programming languages for.

#### What Chlorine does *not* aim to be ####
Chlorine has no intentions of competing with C++, Rust or other higher-level languages - it doesn't aim to be that abstract anyway. Chlorine was built as a compilation target, and was never meant to be a "modern" language that only aims to target "modern" hardware, nor was Chlorine made with portability in mind. Sure, there are some header files (like *porttypes.sah*) that add some portability to the language, but it is still much less portable than languages like Java, for example, and I don't currently have any plans on limiting the number of machines Chlorine can target just to add a bit of portability to it - it is as it is.

Read the `Design Goals` section of this wiki for more information on what this language aims to be.