The `pixy` method of dealing with missing data for π calculation was introduced in [this paper](https://doi.org/10.1111/1755-0998.13326). You can find discussion on the applicability of the `pixy` metric [here](https://doi.org/10.1111/1755-0998.13707) and [here](https://doi.org/10.1111/1755-0998.13738). 

Our choice of Hudson's Fst estimator (and the way of summarizing it over sites) is influenced by [this paper](http://dx.doi.org/10.1101/gr.154831.113) whose authors argue that it is least burdened with assumptions and least biased with variable sample sizes. Usage of Fst estimation for multiple alleles is advocated by Weir and Cockerham [here](http://dx.doi.org/10.2307/2408641).

In earlier versions, we suggested to parallelize `piawka` using [GNU `parallel`](https://doi.org/10.5281/zenodo.1146014). It is nice but carefully typing those long commands gets annoying.
