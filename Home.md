TakeHomeProject_v2 proposed solution:
1.Mergers and Acquisitions articles:
The text to be  processed similar to that use text as a mining . Punctuation
 Is to be removed and all words were down cased. Numerical, percentage  ﬁgures were
replaced with a token. 
To capture multiple word chains, grep function will be used in R  then follow the below steps:
# Step 1: Make a corpus of text file in R
library(dplyr)
# Step 2: Install the package 
library(corpus) library(tm) # install the package first
library(SnowballC)
# Code in R
Text1<- Corpus(VectorSource(text)) %>%
  tm_map(removePunctuation) %>%
  tm_map(removeNumbers) %>%
  tm_map(content_transformer(tolower)) %>%
  tm_map(removeWords,stopwords("english")) %>%
  tm_map(stripWhitespace) %>%
  tm_map(stemDocument)
class(Text1)
#  Document term matrix 
Dtmtext1 = DocumentTermMatrix(Text1)
Dtmtext1
DtmText1RemovedSparse = removeSparseTerms(Text1,.99)
DtmText1RemovedSparse
2.Get the acquired/target company and the acquirer :
To determine whether the ﬁrm was the acquirer (A) or whether the ﬁrm was a target (T)
Then  observations we be counted of  instances of “acquirer” and instances of
“target.”  
Use a logistic regression model to deﬁne the probability distribution (train 80% & test data 20%)
Then evaluation to evaluate the quality of a predictive model, apply it to a test sample.

########################Logistic Regression ########################

Texta = read("data")
View(Texta)
str(Texta)
library(caTools)

# Step 1: Divide data into training and test
#AT variable is acquired/target ,acquired=1 (Yes)  and target=0 (No)
Sample_Text = sample.split(Texta$AT,SplitRatio = .8)
Sample_Text

Text_Train = Texta[Sample_Text,]
View(Text_Train)

Text_Test = Texta[!Sample_Text,]
View(Text_Test)


# Step 2: Run model on Training data frame

Text_Log = glm(AT~.,Text_Train,family="binomial")
summary(Text_Log)
#step 4: Predicting test dataset

Text_test_Pred = predict(Text_Log,Text_Test,type="response")
View(as.data.frame(Text_test_Pred))

Text_test_Pred1 = cbind(Text_Test, Text_test_Pred)
View(Text_test_Pred1)

  
# Step 5: with 50% cut off for probability. 
Text_test_Pred2 = transform(Text_test_Pred1, Text_Pred = ifelse(Text _test_Pred>.5,
                                                                          "YES","NO"))
View(Text_test_Pred2)
#Result File in csv formate 
write.csv(Text_test_Pred2,"result.csv")
# Confusion Matrix 
table(Text_test_Pred2$Texta, Text_test_Pred2$Text_Pred)


Conclusion: This approach uses logistic regression, probability taken .5 which provides the accuracy % through the confusion matrix (Actual –predict) /observation -1 ,if the accuracy % is greater than or equal to 70% ,then increase the cutoff probability to .6 ,then if the accuracy % is greater than or equal to 75%,
Will keep increase the probability to .65, and to .7 and check if the accuracy is increased ,will stop  till reach a point where no more increase the accuracy .
