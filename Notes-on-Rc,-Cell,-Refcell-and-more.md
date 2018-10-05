## Notes on Rc, Cell, Refcell, and 

**Rc:**

Rc<T> is a reference counted pointer, lets us have multiple owning pointers to the same data. The data will be freed when all pointers are out of scope.
Rc is incremented when the Rc is cloned, and decremented each time one of the Rcs goes out of scope. Main responsibility is to ensure that destructors are called for shared data.

**Cell**

Cell provide interior mutability. They contain data which can be manipulated even if the type cannot be obtained in a mutable form.
Cell provides zero cost interior mutability only for Copy types.
If a field is wrapped in Cell, it is an indicator thsat the chunk of data is mutable .

**RefCell** 

Provides interior mutability as well, but isn't restricted to Copy types.
Similar to Cell, it is used for situations where its hard or impossible to satisfy the borrow checker.
RefCell enforces the RWLock pattern at runtime. Ensures that there are never any immutable borrows active  when a mutable borrow is active. 

**Box**
??? Still looking at .. 

Rc vs Arc:
> Rc is the bare-bone reference-counting pointer: cloning it just increments a counter, and when the last Rc pointing to a particular piece of data is dropped, the counter falls down to 0 and that piece of data is dropped too.

> Arc is the atomic version of it, which means it is thread-safe and can be shared across threads (unlike Rc)

**Rc<RefCell<T>> and other configurations (see first link)**
> For example, Rc<RefCell<T>> is one such composition. Rc itself can’t be dereferenced mutably; because Rc provides sharing and shared mutability isn’t good, so we put RefCell inside to get dynamically verified shared mutability. Now we have shared mutable data, but it’s shared in a way that there can only be one mutator (and no readers) or multiple readers.

Relevant links: <br>
https://manishearth.github.io/blog/2015/05/27/wrapper-types-in-rust-choosing-your-guarantees/