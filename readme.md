> Create a readme.md file of your project 

## 1. create python venv

we will create python venv 


## 2. Install python libraries

# web development framework 
```bash
pip install django 
```
# machine learning libraries 
```bash
pip install numpy pandas matplotlib seaborn plotly scikit-learn xgboost
```
# for saving and loading the model 
```bash
pip install joblib 
```
# jupyter notebook support 
```bash
pip install ipykernel 
```
## 3. Train your machine learning model 

1. Find the data 
2. Preprocesses the data 
3. Train the model 
4. Evaluate the model 
5. Save the model 


I have saved the model as `xgb_model.pkl` in the `models` directory . 
> you can see the procedure of ML training a model in the [jupyter notebook]

## 4. create a django project 

``` bash 
django-admin start project tip_prediction
cd tip_prediction 
```

## 5. create a Django app 
```bash
python manage.py  startapp ml_app

```

## 6. update setting.py 

update ml_app in installed app 


## 7. create a form for user input 

by creating forms.py in django  app 


