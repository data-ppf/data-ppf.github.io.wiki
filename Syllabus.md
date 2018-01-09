# Data: Past, Present, and Future

## instructors

Matthew L. Jones (A&S) and Chris Wiggins (SEAS) 

Aaron Plasek (TA)

## location and time

MW 8:40am-9:55am

203 Mathematics Building

## Course description

This course introduces students to critical thinking  and practice regarding the the past, present, and future of data in our lives. Readings and labs cover how students, scholars, and citizens can make sense of data in science, public policy, and our personal lives. 

The intellectual content of the class will comprise 

- the history of human use of data; 
       
- functional literacy in how data are used to reveal insight and support decisions; 
         
- critical literacy in investigating how data and data-powered algorithms shape, constrain, and manipulate our commercial, civic, and personal transactions and experiences; and
         
- rhetorical literacy in how exploration and analysis of data have become part of our logic and rhetoric of communication and persuasion, especially including visual rhetoric.

While introducing students to recent trends in the computational exploration of data, the course will survey the key concepts of "small data" statistics. 


## Requirements

All students will be required to:

- participate in all discussions and laboratory hours (20%)

- respond to readings each week on Slack (5%)

- write one 750 word op-ed on the ethics and practice of using data by midterm (15%)


Students will be assigned, based on their background, into one of two tracks. Basically: students with less technical background will do more technical work, including problem sets; students with more technical background will do more humanistic work, including longer writing assignments

a) more technical background track (60%)

- pursue a semester long project culminating in a 15pp paper and any associated code 

- complete 3 problem sets

- short final presentation on paper



b) more humanistic background track (60%)

- write a 10 pp paper on a topic of their choice

- complete 5 problem sets, these problem sets will involve both computational work and writing work

- short final presentation on paper



# Syllabus 

Tentative and subject to change


## Intro: Data Science today	
 
- Boyd, Danah, and Kate Crawford. 2012. "Critical questions for big data: Provocations for a cultural, technological, and scholarly phenomenon." Information, Communication & Society 15.5: 662-679. http://www.tandfonline.com/doi/abs/10.1080/1369118X.2012.678878

- Wallach, Hannah. Big data, machine learning, and the social sciences: Fairness, accountability, and transparency. Medium. Retrieved December 20, 2014, from https://medium.com/@hannawallach/big-data-machine-learning-and-the-social-sciences-927a8e20460d

*see also (optionally)*

- Mayer-Schonberger, Viktor, and Kenneth. Cukier. 2013. Big Data: A Revolution That Will Transform How We Live, Work, and Think. Boston: Houghton Mifflin Harcourt. Introduction and Chapter 5 "Datafication" pp. 73-98 (PDF)


**LAB**

  - connecting to our jupyter server, intro to Python

  - getting data (wget) & exploring data provenance


## "pure" data is an oxymoron

- Desrosieres, Alain. "Prefects and Geometers" in *The Politics of Large Numbers: A History of Statistical Reasoning*. Cambridge, Mass.: Harvard University Press, 1998, ch 1. (book available through Slack)

- Sarah Igo, *The Averaged American* (Harvard, 2007), introduction.

- Zeynep Tufekci, 2014. Engineering the public: Big data, surveillance and computational politics, First Monday, Volume 19, Number 7 - 7 July 2014 http://firstmonday.org/ojs/index.php/fm/article/view/4901/4097

optional: 

- Lerman, J. (2013). Big data and its exclusions. Stanford Law Review, 66, 55-63. 

**LAB**

- graphing data & data exploration (matplotlib, numpy) 
- basic python data manipulation (pandas)

 

## Making sense of data: early cultural and mathematical explorations; Laplace, Gauss, Legendre

- Desrosieres, Alain. "Judges and Astronomers" in *The Politics of Large Numbers: A History of Statistical Reasoning*. Cambridge, Mass.: Harvard University Press, 1998, ch 2.

- Legendre, *On Least Squares* (https://www.york.ac.uk/depts/maths/histstat/legendre.pdf)

**LAB**

  - 'cleaning' data: how data were generated, our mental model of these artifact, and resolving this gap
  - exploring data visually
  

## State statistics, average "men" and social mathematics

- Desrosieres, Alain. "Averages and the Realism of Aggregates" in *The Politics of Large Numbers: A History of Statistical Reasoning*. Cambridge, Mass.: Harvard University Press, 1998, ch 3.

- Adolphe Quetelet, “Preface” and “Introductory,” *A Treatise on Man* (1842), https://ia801409.us.archive.org/27/items/treatiseonmandev00quet/treatiseonmandev00quet_bw.pdf

see also: Theodore M. Porter, *The Rise of Statistical Thinking, 1820-1900* (Princeton, N.J.: Princeton University Press, 1986), chap.2
 

**LAB**

  - exploratory data analysis
  - outliers and anomalies
  - design, rhetoric, and interpretation



## Data, science and eugenics: "statistics" and the birth of p-values

- Stephen J. Gould, *Mismeasure of Man*, ch. 3

- Desrosieres, Alain. "Correlation and the Realism of Causes," in *The Politics of Large Numbers: A History of Statistical Reasoning*. Cambridge, Mass.: Harvard University Press, 1998, ch 4. 

- Student (W. S. Gosset), "The Probable Error of a Mean," *Biometrika*, 6 (1908), 1-25. (https://www.jstor.org/stable/2331554)

see also: Gillham, Nicholas. "Sir Francis Galton and the Birth of Eugenics." Ann. Rev. Genet. 35 (2001): 83-101.


**LAB**
 - modeling, prediction, and interpretation
 - regression

 
## Canonization and "mathematical statistics"; Neyman, Pearson, and sampling

- Desrosieres, Alain. "The Part for the Whole: Monographs or Representative Samplings" in *The Politics of Large Numbers: A History of Statistical Reasoning*. Cambridge, Mass.: Harvard University Press, 1998, ch 7.

*SAMPLING:*

- Neyman, Jerzy. "On the Two Different Aspects of the Representative Method: The Method of Stratified Sampling and the Method of Purposive Selection." Journal of the Royal Statistical Society 97, no. 4 (1934): 558. doi:10.2307/2342192.

*MORE PHILOSOPHICAL READING:*

- Fisher, R. A. (1955), "Statistical Methods and Scientific Induction". Journal of The Royal Statistical Society (B) 17: 69-78. 

- Neyman, J. (1956), "Note on an Article by Sir Ronald Fisher," Journal of the Royal Statistical Society. Series B (Methodological), 18: 288-294. 

- Pearson, E. S. (1955), "Statistical Concepts in Their Relation to Reality," Journal of the Royal Statistical Society, B, 17: 204-207. 


**LAB**

  - 'weak' prediction and cross validation
  - 'strong' prediction and causality
 
 
## Computers and Science: some historigraphical models

- Paul Edwards, *A Vast Machine* (MIT Press, 2010), chs. 7 (skim technical parts), 10-13, 15, conclusion.

- Peter Galison, "Computer simulations and the trading zone," in *The disunity of science: Boundaries, contexts, and power*, ed. Peter Galison and David J. Stump (Stanford, CA: Stanford University Press, 1996), 118-157

- John Agar, "What Difference Did Computers Make?" *Social Studies of Science*, 36/6, 2006: 869-907.


**LAB**

## Expert systems, the knowledge acquisition bottleneck, and the move to prediction

READINGS TBA


**LAB**

  - model selection via cross validation
  - statistical significance and p-value hacking


## Computing with data; Tukey, 'exploratory' vs 'confirmatory' modeling with real data

- Tukey, "The Future of Data Analysis." Accessed April 8, 2013. http://projecteuclid.org/DPubS?verb=Display&version=1.0&service=UI&handle=euclid.aoms/1177704711&page=record.

- Diaconis, Persi. "Theories of data analysis: from magical thinking through classical statistics."  In *Exploring Data Tables, Trends and Shapes*. Edited by D. Hoaglin, F. Mosteller, and J. Tukey.  1"36. New York: Wiley, 1985.

**LAB**

  - prediction via classification
  - design choices for practitioners       
      


## Bell Labs and 'data exhaust'; Chambers, Gentleman

- Chambers, "Computing With Data" (http://www.stat.ucla.edu/~cocteau/stat202a/resources/docs/Neyman98.pdf)

- Cleveland, William S. "A Model for Studying Display Methods of Statistical Graphics." *Journal of Computational and Graphical Statistics* 2, no. 4 (December 1993): 323. doi:10.2307/1390686.


**LAB**

  - clustering 
            

## Software and data; Data-driven Statistics

- Breiman, Leo. "Statistical Modeling: The Two Cultures." *Statistical Science* 16 (2001): 199-215.

- Shmueli, Galit. “To Explain or to Predict?” Statistical Science 25, no. 3 (August 2010): 289–310. doi:10.1214/10-STS330.

**LAB**

  - prescription, reinforcement learning, and causality
       

## Statistics and discontents, including reproducibility, p-value hacking and other crises;

- Halsey, Lewis G., Douglas Curran-Everett, Sarah L. Vowler, and Gordon B. Drummond. "The Fickle P Value Generates Irreproducible Results." Nature Methods 12, no. 3 (March 2015): 179-85. doi:10.1038/nmeth.3288.

- Cleveland, William S. "Data Science: An Action Plan for Expanding the Technical Areas of the Field of Statistics." *International Statistical Review / Revue Internationale de Statistique* 69, no. 1 (April 2001): 21. doi:10.2307/1403527.

**LAB**

  - bandits and optimization


## Scale: Database Practitioners and modern incarnations 

- Scaling algorithms and epistemic choices 
- Distributed computing: Map Reduce/Hadoop 

- Palekar, Pratwiraj M. "Google's Bigtable." Accessed February 17, 2014. http://sdmcse2006.pbworks.com/f/GoogleBIGTABLE(2sd06cs066)Formatted.pdf.

- Hammerbacher, Jeff. "Information Platforms and the Rise of the Data Scientist." In *Beautiful Data: The Stories Behind Elegant Data Solutions*, 73-84. Sebastopol, Calif.: O'Reilly Media, 2009.

**LAB**

  - contextual bandits

## Reinscribing social difference

- Sweeney, L. Discrimination in Online Ad Delivery. *Communications of the Association of Computing Machinery (CACM)*, Vol. 56 No. 5, Pages 44-54 DOI 10.1145/2447976.2447990

**LAB**

  - ethics and capabilities


## Privacy 1: the example of medical data

- Schadt, Eric E. 2012. "The changing privacy landscape in the era of big data." Molecular Systems Biology 8.1: 612.
http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3472686/

- Evans, Barbara J, Michael O Dorschner, Wylie Burke, and Gail P Jarvik. 2014. "Regulatory changes raise troubling questions for genomic testing." Genet Med 16:799-803. http://dx.doi.org/10.1038/gim.2014.127

- Roberts, J. Scott, Dana Dolinoy, and Beth A. Tarini. 2014. "Emerging Issues in Public Health Genomics." Annual Review of Genomics and Human Genetics 15.1:461-80. http://www.ncbi.nlm.nih.gov/pubmed/25184533

**LAB**

  - data products and productionalization of algorithms
  
 ## Privacy 2: surveillance
 
 TBA
  
  

## Algorithms and accountability

- Felten, E. (2012, September 12, 2012). Accountable algorithms. Freedom to tinker. Retrieved May 2, 2013, from https://freedom-to-tinker.com/blog/felten/accountable-algorithms/

- Nick Seaver, "Knowing Algorithms," https://static1.squarespace.com/static/55eb004ee4b0518639d59d9b/t/55ece1bfe4b030b2e8302e1e/1441587647177/seaverMiT8.pdf

## Final presentations

schedule to be announced


# Additional Secondary Sources

- David, H. A. and Edwards, A. W. F., eds. Annotated Readings in the History of Statistics /. Edited by. New York: Springer, c2001.

- Hacking, Ian. The Taming of Chance. Cambridge: Cambridge University Press, 1990.

- Daston, Lorraine. Classical Probability in the Enlightenment. Princeton: Princeton University Press, 1988.

- Freedman, David A. "Statistical models and shoe leather." Sociological methodology 21.2 (1991): 291-313.

- Chambers, John M. "Greater or lesser statistics: a choice for future research." Statistics and Computing 3.4 (1993): 182-184.

- Efron, Bradley. "Bootstrap methods: another look at the jackknife." Breakthroughs in Statistics. Springer New York, 1992. 569-593.

- Box, George EP. "Science and statistics." Journal of the American Statistical Association 71.356 (1976): 791-799.
