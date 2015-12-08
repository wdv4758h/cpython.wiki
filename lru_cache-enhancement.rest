.. code-block:: python

    from functools import lru_cache
    from time import sleep

    mycache = {}

    @lru_cache(maxsize=None, cache=mycache)
    def f(a, b):
        sleep(10)
        return a + b

    @lru_cache(maxsize=None, cache=mycache)
    def g(a, b):
        return a + b

    if __name__ == '__main__':
        g(1, 1)
        f(1, 1)     # has cache