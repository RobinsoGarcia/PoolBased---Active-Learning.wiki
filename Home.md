THIS README FILE IS A WORK IN PROGRESS! I suggest checking the final_project.pdf file and the bibliographic references for a better understanding of the code.

# class active():
    `def __init__(self,X=[],y=[],X_=[],y_=[],method='random',density_method='none',sparse=False):`

    X,y: Train data and labels
    X_,y_: Test data and labels
    method: type of active learning approach (see final_paper.pdf)
        eg: 'random', 'least_confident', 'margin' or 'entropy'

    density_method: 'none', 'euclidean' or 'cosine' (cosine similarity)

    sparse: True or False, indicate if the input data is sparse or not.

# relevant attributes:

    self.clf = LogisticRegression(penalty='l2',C=1):
      it can take the form of any classifier as long as the methods fit and predict_proba are available.

    self.sample_size=10
      Number of samples to select from the pool at each query

    self.min_pool=20
      minimum number of datapoints in the pool (starting point)

    self.set_pool()
      initialize the pool

    self.update()
      update the pool

    self.qbc_method
      criteria used by the committee: 'least_confident', 'margin' or 'entropy'

    self.qbc_sampling
      percentage of the data sampled at each iteration (bootstraping)

    self.n_splits=3
      number of commitees formed using the boostraped data.


# Some possible scenarios 

      scenario_data = {'uncertainty':{0:['least_confident','none','none'],
      1:['margin','none','none'],
      2:['entropy','none','none'],
      3:['least_confident','euclidean','none'],
      4:['margin','euclidean','none'],
      5:['entropy','euclidean','none']}}
      6:{'boosting':{0:['boosting','euclidean','margin']},
      'bagging':{0:['bagging','euclidean','margin']}}


# Other 
The main archive is active.py which is a class that does all active learning work. This is a work in progress but for the purpose of the final project, it has all implementations ready to go. Since providing these files werent required I haven't added explanations. However, looking at the paper's diagram, the main file, and the active class should give a good idea of whats happening in the background.

Again there are implementations on this file that goes beyond the scope of the project. For instance, there is a function called clustering, which is a preliminary test on using data structuring, bagging and stochastic method to select new queries (please disregard, though it is working).

