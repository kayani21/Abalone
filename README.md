abalone <- read.csv("C:/Users/Kayla/Downloads/abalone/abalone.data", header = FALSE)

abalone <- read.csv("abalone.data", header = FALSE)

#️ Add column names to make the data easier to read
colnames(abalone) <- c("Sex", "Length", "Diameter", "Height", 
                       "WholeWeight", "ShuckedWeight", 
                       "VisceraWeight", "ShellWeight", "Rings")

#Convert 'Sex' column to a category (not a #)
abalone$Sex <- as.factor(abalone$Sex)

#Shows the first few rows of the dataset
head(abalone)

#install.packages("rpart") -> for building decision trees
#install.packages("rpart.plot") ->for plotting trees visually
#install.packages("caret")-> for data splitting into training and testing

#Load the libraries (do this every time you run the code)
library(rpart)
library(rpart.plot)
library(caret)

set.seed(123)  # so results are the same every time

# Creates the index for 80% of data
train_index <- createDataPartition(abalone$Rings, p = 0.8, list = FALSE)

# Split the data
abalone_train <- abalone[train_index, ]
abalone_test  <- abalone[-train_index, ]
# method = "anova" since we're going to be predicting a number, 
# Builds the regression tree to predict 'Rings'(age)
tree_model <- rpart(Rings ~ ., data = abalone_train, method = "anova")

# This is to plot the tree
rpart.plot(tree_model)
