These are convenience classes that wrap around AngelScript objects. They handle reference counting for you in much the same way `std::shared_ptr` and `std::unique_ptr` do.

The main difference between the two is `OwnedObject` assumes ownership of the objects you give it, meaning it won't increment the object's reference counter, whilst `SharedObject` does not assume ownership and so it will increment the object's reference counter when it receives the object.

Here are equivalent examples showcasing the differences between these classes:

```cpp
{
    const auto pEngine = asCreateScriptEngine();
    // The engine's reference counter is 1.

    as::SharedObject engine(pEngine);
    // The engine's reference counter is now 2!

    pEngine->Release();
    // The engine's reference counter is now 1.
    // pEngine should no longer be used.

    const auto count = engine->GetGlobalFunctionCount();
    // Notice that the SharedObject wrapper still holds a reference!
}

// That reference has now been dropped and the engine has been destructed.
```

```cpp
{
    as::OwnedObject engine(asCreateScriptEngine());
    // engine now owns the asIScriptEngine pointer.
    // asCreateScriptEngine() initializes the engine's reference counter
    // to 1, and its result is moved straight into the wrapper object.
}

// engine's destructor decrements the reference counter, which triggers the
// underlying asCScriptEngine destructor since the counter has reached 0.
```

The `Object` wrapper classes perfectly illustrate the two approaches you can take when working with this library: either you retain as much control over the lifetime of AngelScript's objects as possible, or you can surrender that control to RAII classes.