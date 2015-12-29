On debian based systems fpm-fry issues this hint: `/var/lib/apt/lists is not empty, you could try to speed up builds with --update=never`. I have to be honest that this hint is not very obvious.

## Small excursion: Caching

Docker relies heavily on caching build steps. Caching inherently has two possible problems: *false misses* and *false hits*.

- False misses are bad performance-wise but the results can be recalculated correctly
- False hits are very good performance-wise but the results may be wrong

So if you think about that false hits are the bigger issue for package building. Therefore the cache and cache invalidation should be designed to avoid false hits.

## Small excursion: Docker caching and apt

Most apt based Dockerfiles one finds around in the internet looks like this:
```
run apt-get --yes update && apt-get install ....
```
and this works if you define "works" by "not gives an error". However, this line is prone to generate false hits. Consider you ran this line some time ago. Now the package lists on the server have changed but since the line didn't change docker doesn't invalidate the cache.

