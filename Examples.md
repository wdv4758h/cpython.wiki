Save lru_cache by pickle :

.. code-block:: python

    import os
    import pickle
    from functools import lru_cache

    filename = "cache.pickle"
    cache = {}


    def load_cache():
        global cache
        if os.path.isfile(filename):
            with open("cache.pickle", "rb") as f:
                cache = pickle.load(f)
                print("load  ", cache)


    def store_cache():
        with open(filename, "wb") as f:
            pickle.dump(cache, f)
            print("store ", cache)


    load_cache()


    @lru_cache(maxsize=None, cache=cache)
    def func(*args, **kwargs):
        print("call function", args, kwargs)
        return 42


    if __name__ == '__main__':

        func(123)
        func(234)
        func(345)
        func(int(input()))

        store_cache()