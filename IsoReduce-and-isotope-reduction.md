This wiki explains the basic theory behind the reduction of raw Picarro isotope data in the IsoReduce software. 
It further provides the documentation and best practices for how to operate and use the software in your research.

## Principle of isotope reduction

The main idea behind isotope reduction is to take all the measurements from a sample (multiple measurements per injections, multiple injections per sample, etc.) and *reduce* those into a single measurement per sample. 
This involves a number of error corrections which must be accounted for to generate unbiased results.
`IsoReduce` corrects for inter-injection memory, intra-run measurement drift, and corrections based on isotope standard values.
Another advantage of the data reduction and corrections in `IsoReduce` is the ability to use fewer injections while still generating accurate and precise results.
Using this software, you can use 5-6 injections with what would sometimes take double that witht he default Picarro settings (simply through out the first 3-6 injections and average the remaining ones).
I will briefly describe the theory behind each of the three injection corrections in IsoReduce.

### Memory correction

Due to the nature of cavity ringdown spectroscopy, a given injection's value will be influenced by the preceding injection values. 
IsoReduce uses two methods to correct for this. 
The first is a geometric mixing model.
This assumes that the current injection's measured value is a geometrically-weighted sum of the sample's true value and it's previous injections.

![\delta_i = r\delta_T + \sum_{k=1}^N r^{k+1}\delta_{i-k}](https://latex.codecogs.com/gif.latex?%5Cdelta_i%20%3D%20r%5Cdelta_T%20&plus;%20%5Csum_%7Bk%3D1%7D%5EN%20r%5E%7Bk&plus;1%7D%5Cdelta_%7Bi-k%7D)

IsoReduce assumes a 4-component mixing (the true injection value and the 3 preceding values) and assuming a decay ratio (r) between terms of (1/2).
The equation for the true isotope value therefore becomes:

![\delta_T = \frac{1}{r} \left(\delta_i - \sum_{k=1}^3 r^{k+1}\delta_{i-k} \right)](https://latex.codecogs.com/gif.latex?%5Cdelta_T%20%3D%20%5Cfrac%7B1%7D%7Br%7D%20%5Cleft%28%5Cdelta_i%20-%20%5Csum_%7Bk%3D1%7D%5E3%20r%5E%7Bk&plus;1%7D%5Cdelta_%7Bi-k%7D%20%5Cright%29)

where r=1/2. 

This geometric mixing model works best for situations where the isotopic values between nearby injections do not vary substantially.
If the maximum difference between ^18^O isotopes for all injections of a sample (and the three preceding injections) exceeds 3 per mil (and 25 for D), IsoReduce switches to a power-series curve-fitting routine to perform memory correction.
This method benefits from the large spread in isotopic values to produce more accurate results than the mixing model on injections with a large spread.


