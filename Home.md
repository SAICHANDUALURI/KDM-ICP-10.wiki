Welcome to the KDM-ICP-10 wiki!      
In this assignment I had learned to build a deep learning model and also finding accuracy.           
1) I had run the source code sucessfully.        
 Firstly we should change the runtime type as GPU as it takes less time for training.         
![](https://github.com/SAICHANDUALURI/KDM-ICP-10/blob/main/DOCUMENTS.10/ICP10-01.JPG)         
 Here I had imported some libraries like            
    pandas which is used for reading the data,        
    numpy which creates some arrays,       
    seaborn for visualization of plots,      
    stopwords to remove unnecessary words,      
    matplotlib also used for generating plots,       
    train_test split which splits the data into traing and testing,     
    count vectorizer which changes texts into vectors.         
 We should download the dataset and read the data.         
![](https://github.com/SAICHANDUALURI/KDM-ICP-10/blob/main/DOCUMENTS.10/ICP10-2.JPG)           
  df.shape which shows the no.of rows and columns.Later we will drop some unecessary columns.       
![](https://github.com/SAICHANDUALURI/KDM-ICP-10/blob/main/DOCUMENTS.10/ICP10-3.JPG)           
  Calculation of polarity rating as positive,neutral,negative.         
![](https://github.com/SAICHANDUALURI/KDM-ICP-10/blob/main/DOCUMENTS.10/ICP10-4.JPG)           
  Plot the graph where the rating on x-axis and count on y-axis.           
![](https://github.com/SAICHANDUALURI/KDM-ICP-10/blob/main/DOCUMENTS.10/ICP10-5.JPG)           
  Plot the polarity rating count with positive,neutral,negative bars on x-axis and count on y-axis.          
![](https://github.com/SAICHANDUALURI/KDM-ICP-10/blob/main/DOCUMENTS.10/ICP10-6.JPG)          
![](https://github.com/SAICHANDUALURI/KDM-ICP-10/blob/main/DOCUMENTS.10/ICP10-7.JPG)          
![](https://github.com/SAICHANDUALURI/KDM-ICP-10/blob/main/DOCUMENTS.10/ICP10-8.JPG)          
![](https://github.com/SAICHANDUALURI/KDM-ICP-10/blob/main/DOCUMENTS.10/ICP10-9.JPG)          
![](https://github.com/SAICHANDUALURI/KDM-ICP-10/blob/main/DOCUMENTS.10/ICP10-10.JPG)          
![](https://github.com/SAICHANDUALURI/KDM-ICP-10/blob/main/DOCUMENTS.10/ICP10-11.JPG)          
![](https://github.com/SAICHANDUALURI/KDM-ICP-10/blob/main/DOCUMENTS.10/ICP10-12.JPG)          
![](https://github.com/SAICHANDUALURI/KDM-ICP-10/blob/main/DOCUMENTS.10/ICP10-13.JPG)          
![](https://github.com/SAICHANDUALURI/KDM-ICP-10/blob/main/DOCUMENTS.10/ICP10-14.JPG)      
            
a) I had changed the train/test ratio 75:25 , 63:37 , 58:42 and got the following test accuracy and compared the results with original settings.               
   ![](https://github.com/SAICHANDUALURI/KDM-ICP-10/blob/main/DOCUMENTS.10/ICP10-a.JPG)        
b) I had added and dropped a layer and got the following test accuracy and compared the results with original settings.            
   ![](https://github.com/SAICHANDUALURI/KDM-ICP-10/blob/main/DOCUMENTS.10/ICP10-b.JPG)       
c) I had changed the dropout ratio in the model to 0.3 and 0.1 and compared results with original configuration (drop out =0.5).        
   ![](https://github.com/SAICHANDUALURI/KDM-ICP-10/blob/main/DOCUMENTS.10/ICP10-c.JPG)        
d) I had Reduced the sampling of negative and neutral tweets and train the model and compared it's performance with original model.      
   ![](https://github.com/SAICHANDUALURI/KDM-ICP-10/blob/main/DOCUMENTS.10/ICP10-d.JPG)         
e) I had Changed the batch size to 150 and 178 and got the reduced test accuracy as in the following figure,       
   ![](https://github.com/SAICHANDUALURI/KDM-ICP-10/blob/main/DOCUMENTS.10/ICP10-e.JPG)       
[YOUTUBE](https://youtu.be/qYEcVWcvfGQ)        
[GITHUB](https://github.com/SAICHANDUALURI/KDM-ICP-10)        
[COLAB](https://colab.research.google.com/drive/1_xZ2kn6H4dpl991ui9WTvdJZmlA3NI9B#scrollTo=yTadjBvLfe)            