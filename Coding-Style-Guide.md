# Coding Style Guide

## Immutable vs Mutable Object

- Consider to choose Immutable. Prohibit changing object brings lot of benefits.

  Why? <br>
  It reduce the cases need to be considered. (ex. prop x is ensured nonnull If the factory marks the property as Nonnull)
  
  Why? <br>
  No need to consider race condition under Multithreading.

## Builder
- Introduce Builder if the constructor takes many arguments.

  Why? <br>
  In Java there's no label for argument so it is hard to initialize object if constructor takes many arguments.

- Builder class is defined as inner class of the Class to be initialized.

  Why? <br>
  To unify the style in SDK.

- Builder is created with static factory method prefixed with `newBuilder`.

  Why? <br>
  To unify the style in SDK.
