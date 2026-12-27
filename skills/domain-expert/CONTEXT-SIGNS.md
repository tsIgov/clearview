# Signs the set of bounded contexts needs to change

## A new bounded context or a split

- One term is used with two meanings inside the same bounded context.
- The purpose can only be stated as two unrelated jobs.
- A group of terms and business decisions in a canvas never refers to the rest.
- A new concept fits no existing bounded context's purpose.
- One bounded context holds many of the important business decisions, and many other bounded contexts depend on it.

## A merge or a removal

- Two bounded contexts always change together.
- Most of the messages each one sends go to the other.
- Two bounded contexts define the same terms the same way, nothing translates between them, and the relationship between them isn't conformist or a shared kernel.
- A bounded context's purpose no longer describes anything the code does.
