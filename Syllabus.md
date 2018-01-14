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
 
- Boyd, Danah, and Kate Crawford. 2012. "Critical questions for big data: Provocations for a cultural, technological, and scholarly phenomenon." *Information, Communication & Society* 15.5: 662-679. http://www.tandfonline.com/doi/abs/10.1080/1369118X.2012.678878

- Wallach, Hannah. Big data, machine learning, and the social sciences: Fairness, accountability, and transparency. *Medium*. Retrieved December 20, 2014, from https://medium.com/@hannawallach/big-data-machine-learning-and-the-social-sciences-927a8e20460d

*see also (optionally)*

- Mayer-Schonberger, Viktor, and Kenneth. Cukier. 2013. Big Data: A Revolution That Will Transform How We Live, Work, and Think. Boston: Houghton Mifflin Harcourt. Introduction and Chapter 5 "Datafication" pp. 73-98 (PDF)


**LAB**

  - connecting to our jupyter server, intro to Python

  - getting data (wget) & exploring data provenance


## "pure" data is an oxymoron

- Desrosieres, Alain. "Prefects and Geometers" in *The Politics of Large Numbers: A History of Statistical Reasoning*. Cambridge, Mass.: Harvard University Press, 1998, ch 1. 

- Sarah Igo, *The Averaged American* (Harvard, 2007), introduction.

- Zeynep Tufekci, 2014. Engineering the public: Big data, surveillance and computational politics, *First Monday*, Volume 19, Number 7 - 7 July 2014 http://firstmonday.org/ojs/index.php/fm/article/view/4901/4097

optional: 

- Lerman, J. (2013). Big data and its exclusions. Stanford Law Review, 66, 55-63. 

**LAB**

- graphing data & data exploration (matplotlib, numpy) 
- basic python data manipulation (pandas)

 

## Making sense of data: early cultural and mathematical explorations

- Desrosieres, Alain. "Judges and Astronomers" in *The Politics of Large Numbers: A History of Statistical Reasoning*. Cambridge, Mass.: Harvard University Press, 1998, ch 2.


Hankins, Thomas L. “A ‘Large and Graceful Sinuosity’: John Herschel’s Graphical Method.” Isis 97, no. 4 (December 2006): 605–33. https://doi.org/10.1086/509946.

Bouk, Daniel B. How Our Days Became Numbered: Risk and the Rise of the Statistical Individual. London: University of Chicago Press, 2015.

Dan Bouk, How our days became numbered, ch 4.


OPTIONAL:
- Legendre, *On Least Squares* (https://www.york.ac.uk/depts/maths/histstat/legendre.pdf)


**LAB**

  - 'cleaning' data: how data were generated, our mental model of these artifact, and resolving this gap
  - exploring data visually
  

## State statistics, average "men" and social mathematics

- Desrosieres, Alain. "Averages and the Realism of Aggregates" in *The Politics of Large Numbers: A History of Statistical Reasoning*. Cambridge, Mass.: Harvard University Press, 1998, ch 3.

- Adolphe Quetelet, “Preface” and “Introductory,” *A Treatise on Man* (1842), https://ia801409.us.archive.org/27/items/treatiseonmandev00quet/treatiseonmandev00quet_bw.pdf

OPTIONAL:
 Theodore M. Porter, *The Rise of Statistical Thinking, 1820-1900* (Princeton, N.J.: Princeton University Press, 1986), chap. 2
 

**LAB**

  - exploratory data analysis
  - outliers and anomalies
  - design, rhetoric, and interpretation



## Data, science and eugenics: "statistics"

- Stephen J. Gould, *Mismeasure of Man*, ch. 3

- Desrosieres, Alain. "Correlation and the Realism of Causes," in *The Politics of Large Numbers: A History of Statistical Reasoning*. Cambridge, Mass.: Harvard University Press, 1998, ch 4. 

- Galton, Francis. “Typical Laws of Heredity,” *Royal Institution of Great Britain. Notices of the Proceedings at the Meetings of the Members* 8 (February 16, 1877): 282ff.


OPTIONAL
- Student (W. S. Gosset), "The Probable Error of a Mean," *Biometrika*, 6 (1908), 1-25. (https://www.jstor.org/stable/2331554)

 Gillham, Nicholas. "Sir Francis Galton and the Birth of Eugenics." Ann. Rev. Genet. 35 (2001): 83-101.


**LAB**
 - modeling, prediction, and interpretation
 - regression

 
## Canonization and "mathematical statistics"; Neyman and Pearson


- Gigerenzer, Gerd, ed. The Empire of Chance: How Probability Changed Science and Everyday Life. Ideas in Context. Cambridge: Cambridge University Press, 1989, ch 3, "the inference Experts," 3.4 3.6 3.7 

- Fisher, R. A. (1955), "Statistical Methods and Scientific Induction". *Journal of The Royal Statistical Society* (B) 17: 69-78. 

- Neyman, J. (1956), "Note on an Article by Sir Ronald Fisher," *Journal of the Royal Statistical Society*. Series B (Methodological), 18: 288-294. 

- Pearson, E. S. (1955), "Statistical Concepts in Their Relation to Reality," *Journal of the Royal Statistical Society*, B, 17: 204-207. 


**LAB**

  - 'weak' prediction and cross validation
  - 'strong' prediction and causality
 
 

**LAB**

  - model selection via cross validation
  - statistical significance and p-value hacking


**LAB**

  - prescription, reinforcement learning, and causality
       


## Cryptography, statistics and WW2

- McGrayne, S. B."Bayes goes to War", in *The Theory That Would Not Die: How Bayes’ Rule Cracked the Enigma Code, Hunted Down Russian Submarines, & Emerged Triumphant from Two Centuries of Controversy*. Yale University Press, 2011, ch. 4.

- Zabell, "Statistics at Bletchley Park", in Field, J. V, James A Reeds, and Whitfield Diffie. *Breaking Teleprinter Ciphers at Bletchley Park: An Edition of I. J. Good, D. Michie and G. Timms: General Report on Tunny with Emphasis on Statistical Methods (1945)*. Wiley-Blackwell, 2015, pp lxxv to xci, xcvii-ci 

- Abbate, J. "Breaking Codes and Finding Trajectories: Women at the Dawn of the Digital Age", *Recoding Gender: Women’s Changing Participation in Computing*. MIT Press, 2012. 14-16, 21-22, bottom of 26-29, 33-35.


## Artificial Intelligence

- Turing, Alan M. “Computing Machinery and Intelligence.” Mind 59, no. 236 (1950): 433–60.

- McCarthy, John, M. L. Minski, N. Rochester, and Claude E. Shannon. “Proposal for the 1956 Dartmouth Summer Research Project on Artificial Intelligence,” August 31, 1955. http://www-formal.stanford.edu/jmc/history/dartmouth.pdf.


1973: The ‘Lighthill Report’ 

OPTION:
the highly entertaining “movie” version of the lighthill report

http://www.aiai.ed.ac.uk/events/lighthill1973/1973-BBC-Lighthill-Controversy.mov


## Computing with data; Tukey, 'exploratory' vs 'confirmatory' modeling with real data

- Tukey, "The Future of Data Analysis." Accessed April 8, 2013. http://projecteuclid.org/DPubS?verb=Display&version=1.0&service=UI&handle=euclid.aoms/1177704711&page=record.

- Diaconis, Persi. "Theories of data analysis: from magical thinking through classical statistics."  In *Exploring Data Tables, Trends and Shapes*. Edited by D. Hoaglin, F. Mosteller, and J. Tukey.  1"36. New York: Wiley, 1985.


**LAB**

  - prediction via classification
  - design choices for practitioners       
      
## Computers and Science: some historigraphical models

- Paul Edwards, *A Vast Machine* (MIT Press, 2010), chs. 5-7. 

- Peter Galison, "Computer simulations and the trading zone," in *The disunity of science: Boundaries, contexts, and power*, ed. Peter Galison and David J. Stump (Stanford, CA: Stanford University Press, 1996), 118-157

- John Agar, "What Difference Did Computers Make?" *Social Studies of Science*, 36/6, 2006: 869-907.


## Bell Labs and 'data exhaust'; Chambers, Gentleman

- Chambers, "Computing With Data" (http://www.stat.ucla.edu/~cocteau/stat202a/resources/docs/Neyman98.pdf)

- Chambers, John M. "Greater or lesser statistics: a choice for future research." Statistics and Computing 3.4 (1993): 182-184.

OPTIONAL:

- Cleveland, William S. "A Model for Studying Display Methods of Statistical Graphics." *Journal of Computational and Graphical Statistics* 2, no. 4 (December 1993): 323. doi:10.2307/1390686.


**LAB**

  - clustering 


# Machine Learning > 1990


- Nilsson, Nils J. *The Quest for Artificial Intelligence: A History of Ideas and Achievements*. Cambridge ; New York: Cambridge University Press, 2010, Machine Learning, online version: https://ai.stanford.edu/~nilsson/QAI/qai.pdf ; only read these sections:

29.5 Unsupervised learning pp 513-515
29.6 Reinforcement learning pp 515-524
29.7 Enhancements pp 524-527

- Breiman, Leo. “Statistical Modeling: The Two Cultures.” *Statistical Science* 16 (2001): 199–215. http://www.jstor.org/stable/2676681

- Cleveland, William S. “Data Science: An Action Plan for Expanding the Technical Areas of the Field of Statistics.” International Statistical Review / Revue Internationale de Statistique 69, no. 1 (April 2001): 21. http://www.jstor.org/stable/1403527  Cleveland was a statistician at Bell Labs and worked closely with Tukey there.

optional:

- Tukey’s paper after 40 years, 
Colin Mallows Source: Technometrics, Vol. 48, No. 3 (Aug., 2006), pp. 319-325
https://www.jstor.org/stable/pdf/25471200.pdf is an assessment of the history of applied computational statistics, with particular attention to the paper “Frontiers of data analysis”, Tukey 1962, which we read earlier. 




**LAB**

  - contextual bandits


**LAB**

  - ethics and capabilities


**LAB**

  - data products and productionalization of algorithms
  


**LAB**

  - bandits and optimization


## Scale: Database Practitioners, web scale data and modern incarnations 

- Scaling algorithms and epistemic choices 
- Distributed computing: Map Reduce/Hadoop 

- Palekar, Pratwiraj M. "Google's Bigtable." Accessed February 17, 2014. http://sdmcse2006.pbworks.com/f/GoogleBIGTABLE(2sd06cs066)Formatted.pdf.

- Hammerbacher, Jeff. "Information Platforms and the Rise of the Data Scientist." In *Beautiful Data: The Stories Behind Elegant Data Solutions*, 73-84. Sebastopol, Calif.: O'Reilly Media, 2009.


## Deep learning

- LeCun, Yann, Yoshua Bengio, and Geoffrey Hinton. “Deep Learning.” *Nature* 521, no. 7553 (May 27, 2015): 436–44. https://doi.org/10.1038/nature14539.

- Marcus, Gary. “Deep Learning: A Critical Appraisal.” ArXiv:1801.00631 [Cs], January 2, 2018. http://arxiv.org/abs/1801.00631.

OPTIONAL 

-  a very conversational piece on the impact of deep learning
on translation, from The New York Times Magazine, from December:
“The Great AI awakening”
https://www.nytimes.com/2016/12/14/magazine/the-great-ai-awakening.html

- a very conversational piece on the impact of deep learning
on the medical profession, particularly radiology, by 
Columbia’s own Siddhartha Mukherjee: “A.I. VERSUS M.D.”
in The New Yorker, from Last week:
http://www.newyorker.com/magazine/2017/04/03/ai-versus-md


## Ethics in data research

- Zook, Matthew, Solon Barocas, danah boyd, Kate Crawford, Emily Keller, Seeta Peña Gangadharan, Alyssa Goodman, et al. “Ten Simple Rules for Responsible Big Data Research.” Edited by Fran Lewitter. PLOS Computational Biology 13, no. 3 (March 30, 2017): e1005399. https://doi.org/10.1371/journal.pcbi.1005399.

- Salganik, M. J. *Bit by Bit: Social Research in the Digital Age*. Princeton University Press, 2017. Chapter 6,  6.1-6.8.


## Attention Economy


- Goldhaber, Michael H.. “The attention economy and the Net.” First Monday [Online], 2.4 (1997): n. pag. Web. 19 Apr. 2017, http://firstmonday.org/ojs/index.php/fm/article/view/519/440

- Frank Pasquale, *Black Box Society*, pp 10-18, 140-167 

- Sweeney, L. Discrimination in Online Ad Delivery. *Communications of the Association of Computing Machinery (CACM)*, Vol. 56 No. 5, Pages 44-54 DOI 10.1145/2447976.2447990 also: https://dataprivacylab.org/projects/onlineads/index.html

- OPTIONAL http://www.vdb.org/titles/television-delivers-people




# Additional Recommended Sources

- David, H. A. and Edwards, A. W. F., eds. Annotated Readings in the History of Statistics /. Edited by. New York: Springer, c2001.

- Hacking, Ian. The Taming of Chance. Cambridge: Cambridge University Press, 1990.

- Daston, Lorraine. Classical Probability in the Enlightenment. Princeton: Princeton University Press, 1988.

- Freedman, David A. "Statistical models and shoe leather." Sociological methodology 21.2 (1991): 291-313.

- Efron, Bradley. "Bootstrap methods: another look at the jackknife." Breakthroughs in Statistics. Springer New York, 1992. 569-593.

- Box, George EP. "Science and statistics." Journal of the American Statistical Association 71.356 (1976): 791-799.
