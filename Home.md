Welcome to the DA332A_Project wiki!

```c#
    public void PickUp(Transform obj)
    {
        if (obj.TryGetComponent(out FlareThrower flareThrower)) {
            flareThrower.numFlares += 5;
            flareThrower.numFlares = Mathf.Max(flareThrower.numFlares, flareThrower.maxNumFlares);
            Destroy(gameObject);
        }
    }
```
