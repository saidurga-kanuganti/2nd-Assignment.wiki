
a)how to install and use spark ,how to access data files.And do some of the following operations like slicing, counting,converting alphabets to case sensitive, sorting , filtering

b)installed spark ,jvm and uploaded the file for which I have to do operations then removed all the punctuations and symbols ,then filtered numerics because main aim is to sort all words with their first letters, then I used map function to make first alphabet to upper case because first letter of sentence will be capital and in the middle of a sentence it will be small so while performing any operation they become two different letters so that the reason I have used that function.then used distinct function to remove duplicates.And applied sortbykey to sort all words in the given data set.

Below are the given commands I have used to achieve my aim.

!apt-get install openjdk-8-jdk-headless -qq > /dev/null !wget -q https://downloads.apache.org/spark/spark-3.0.3/spark-3.0.3-bin-hadoop3.2.tgz !tar xf spark-3.0.3-bin-hadoop3.2.tgz !pip install -q findspark

!ls /usr/lib/jvm/

import os os.environ["JAVA_HOME"] = "/usr/lib/jvm/java-8-openjdk-amd64" os.environ["SPARK_HOME"] = "/content/spark-3.0.3-bin-hadoop3.2"

!pip install pyspark,jvm,

from pyspark import SparkContext, SparkConf conf = SparkConf().setAppName("Big_Data_Application_ICP_2").setMaster("local[*]") script = SparkContext.getOrCreate(conf=conf)

from google.colab import files files.upload()

data = script.textFile('icp2.txt')


a)count() returns the number of elements present in the dataset

data.count()

output:1


a) returns first number elements of the rdd

data.take(1)

Function is defined to strip the white spaces and to remove punctuation.

import string 
def Func(sentence):
 sentence = sentence.translate(sentence.maketrans('','',string.punctuation))
 sentence = sentence.strip() 
 return sentence


Flatmap() returns a new rdd .

words = data.flatMap(lambda sentence: Func(sentence).split())

words.count()

output:245

words.take(10)

output:['As', 'the', 'Labor', 'Day', 'holiday', 'nears', 'many', 'people', 'are', 'planning']

Removes numerics in given data set

words_only = words.filter(lambda x: not x.isnumeric())

words_only.count()

output:244

returns capitals from given set.

capital_words = words_only.map(lambda x: x.capitalize())

cap_words = capital_words.map(lambda x: (x[0], x))

cap_words.count()

output:244

cap_words.take(25)

a)Removes duplicates from given dataset

distinct_words = cap_words.distinct()

distinct_words.count()

output:150

distinct_words.take(25)

words_sorted = distinct_words.reduceByKey(lambda x,y:str(x)+ ',' + ' ' + str(y))

words_sorted.take(10)

returns sorted words from the given dataset

words_sorted_byorder = words_sorted.sortByKey(False)

words_sorted_byorder.take(25)


Faced Challenges


c)we got confused between spark versions so we went to stack overflow and figured out the version that we installed 3.1.2 but we have to use 3.0.2.


Screenshots:

![](https://github.com/saidurga-kanuganti/2nd-Assignment/blob/main/Documents/Screenshot%202021-08-27%20at%201.26.36%20PM.png)

![](https://github.com/saidurga-kanuganti/2nd-Assignment/blob/main/Documents/Screenshot%202021-09-03%20at%201.06.41%20PM.png)

![](https://github.com/saidurga-kanuganti/2nd-Assignment/blob/main/Documents/Screenshot%202021-09-03%20at%201.07.04%20PM.png)

![](https://github.com/saidurga-kanuganti/2nd-Assignment/blob/main/Documents/Screenshot%202021-09-03%20at%201.07.27%20PM.png)

![](https://github.com/saidurga-kanuganti/2nd-Assignment/blob/main/Documents/Screenshot%202021-09-03%20at%201.07.34%20PM.png)



videolink:
![](https://github.com/saidurga-kanuganti/2nd-Assignment/blob/main/Fri%20Sep%2003%202021%2021_42_45.webm)





