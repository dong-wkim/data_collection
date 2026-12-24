<a href="https://github.com/dong-wkim/systematic_review/blob/master/README.md"><img src="https://img.shields.io/badge/1-Systematic_Review-black?style=for-the-badge"/></a>
<a href="https://github.com/dong-wkim/data_collection/blob/master/README.md"><img src="https://img.shields.io/badge/2-Data_Collection-black?style=for-the-badge" /></a>
<a href="https://github.com/dong-wkim/meta-analysis/blob/master/README.md"><img src="https://img.shields.io/badge/3-Meta_Analysis-black?style=for-the-badge" /></a>
<a href="https://github.com/dong-wkim/manuscript/blob/master/README.md"><img src="https://img.shields.io/badge/4-Manuscript-black?style=for-the-badge" /></a>


# Data Collection



Template repository for data collection in systematic reviews and meta-analyses.

```python
%%capture 
#!git remote set-url origin git@github.com:dong-wkim/data_collection.git
!git add -A;git commit -m "Update";git push
```

- [Data extraction](#data-extraction)

  Extraction of the sample size, mean and standard deviation for continuous data, and sample size and number of events for dichotomous (binary) data. If mean and/or standard deviation is not reported in the study, extract the median and the range (minimum and maximum) or interquartile range (difference between the third quartile and the first quartile). This is called the five number summary, which, along with the sample size, can estimate the mean and standard deviation using `conv.fivenum()` in R (or named functions in custom Google Sheets spreadsheet).
  
- [Data transformation](#data-transformation)
- [Data preparation](#data-preparation)

```python
datasets = ["extracted", "reformatted", "sheets_for_analysis"]
for dataset in datasets:
    import pandas as pd
    df = pd.read_csv(f"./data/{dataset}/{dataset}.csv", encoding = "utf-8", index_col = False)
    globals()[dataset] = df

```

```python
extracted.head()
```

## Data extraction

```python
import_data("./.templates", ".csv")
```

(1) contrast two independent (either experimentally created or naturally occurring) groups.  
(2) describe the direction and strength of the association between two variables.  
(3) summarize some characteristic or attribute of individual groups.  
(4) quantify change within a single group or the difference between two matched/paired samples.  

(a) a quantitative variable (e.g., amount of depression as assessed by a rating scale).  
(b) a dichotomous (binary) variable (e.g., remission versus no remission).   
(c) a count of events per time unit (e.g., number of migraines per year).  
(d) a mix of the types above.  

```python
files = list_files("./data/extracted", ".csv")
```

```python
dfs = import_data("./data/extracted", ".csv")
```

```python
dfs = { # data frames imported by import_data custom function:
    "extracted": extracted,
    
    # split by data type:
    "continuous": continuous,
    "dichotomous": dichotomous,
    
    # split by outcome:
    "lysholm": lysholm,
    "tegner": tegner,
    "graft_failure": graft_failure,
    "lachman_1": lachman_1,
    "instrumented_laxity": instrumented_laxity,
    "pivot_shift_1": pivot_shift_1,
    "lachman_2": lachman_2,
    "pivot_shift_2": pivot_shift_2,
    "ikdc_subjective": ikdc_subjective
}
```

```python
extracted.columns
```

```python
outcomes = extracted["outcome"].unique()

arm_dfs = []
contrast_dfs = []

for outcome in outcomes:
    data = extracted[extracted["outcome"] == outcome]
    df = data[["id", "study", "subgroup", "outcome", "data_type", 
               "ni", "yi", "sdi", 
               "min", "q1", "median", "q3", "max", 
               "total", "male", "female", 
               "months", "years", "term"
              ]
        ].copy()

    arm_dfs.append(df)
    
    df["group"] = df.groupby(["id"]).cumcount() + 1
    
    wide = (df.pivot(index = ["id", "study", "outcome"],
                   columns = "group",
                   values = ["subgroup", "ni", "yi", "sdi"]
                  )
       )
    
    wide.columns = [
        f"{variable}{group}"
        for variable, group in wide.columns
    ]
    
    wide = wide.reset_index()
    contrast_dfs.append(wide)

extracted = pd.concat(arm_dfs)
reformatted = pd.concat(contrast_dfs)
```

```python
extracted.to_csv("./data/extracted.csv", encoding = "utf-8", index = False)
reformatted.to_csv("./data/reformatted.csv", encoding = "utf-8", index = False)
```

```python

```

## Data transformation

<!-- #region -->
```R

conv.fivenum(min, q1, median, q3, max, n, 
             data, include,
             method="default", 
             dist="norm", 
             transf=TRUE, 
             test=TRUE,
             var.names=c("mean","sd"), 
             append=TRUE, replace="ifna"
             )

```
<!-- #endregion -->

<!-- #region -->
```R
escalc(measure, ai, bi, ci, di, 
       n1i, n2i, 
       x1i, x2i, 
       t1i, t2i, 
       m1i, m2i, 
       sd1i, sd2i, 
       xi, mi, ri, ti, fi, pi, sdi, r2i, mini, maxi, 
       ni, yi, vi, sei,
       data, slab, flip, subset, include,
       add=1/2, to="only0", drop00=FALSE,
       vtype="LS", correct=TRUE, cutoff,
       var.names=c("yi","vi"), add.measure=FALSE,
       append=TRUE, replace=TRUE, digits, ...)
```
<!-- #endregion -->

```R
library(readr)
data <- read.csv("./data//data_type/continuous.csv")
data <- conv.fivenum(data, 
                     #include,
                     min = min, q1 = q1, median = median, q3 = q3, max = max, n = ni, 
                     method = "default", dist = "norm", transf = TRUE, test = TRUE,
                     var.names = c("mie","sdie"), append = TRUE, replace = "ifna"
)

write.csv(data, "./data/extracted/data_type/continuous.csv")
```

```python
extracted = pd.read_csv("./data/extracted/data_type/continuous.csv", encoding = "utf-8", index_col = False)
#extracted = extracted.drop(columns = ["Unnamed: 0", "X.1", "X", "Unnamed..0"])
#extracted = extracted.fillna("")
extracted.to_csv("./data/extracted/data_type/continuous.csv", encoding = "utf-8", index = False)
table = extracted.to_markdown()
table = table.replace("nan", "")
from IPython.display import display, Markdown
display(Markdown(table))
```

```
escalc(measure, ai, bi, ci, di, n1i, n2i, x1i, x2i, t1i, t2i,
       m1i, m2i, sd1i, sd2i, xi, mi, ri, ti, fi, pi,
       sdi, r2i, mini, maxi, ni, yi, vi, sei,
       data, slab, flip, subset, include,
       add=1/2, to="only0", drop00=FALSE,
       vtype="LS", correct=TRUE, cutoff,
       var.names=c("yi","vi"), add.measure=FALSE,
       append=TRUE, replace=TRUE, digits
)
```

```python
import pandas as pd

datasets = ["extracted", "reformatted", "sheets_for_analysis"]

# import datasets as data frames
dfs = []
for dataset in datasets:
    data = pd.read_csv(f"./data/{dataset}/{dataset}.csv", encoding = "utf-8", index_col = False)
    globals()[dataset] = data
    dfs.append(data)

dataframes = dict(zip(datasets, dfs))

# split up dataframes by outcome:
```

```python

```

## Data preparation

```python
outcomes = ["ikdc_subjective", "lysholm", "tegner", "instrumented_laxity"]

for dataset, df in dataframes.items():
    for outcome in outcomes:
        dat = df[df["outcome"] == outcome]
        dat.to_csv(f"../data_collection/data/{dataset}/outcomes/{outcome}.csv", encoding = "utf-8", index = False)
        dat.to_csv(f"./data/outcomes/{outcome}.csv", encoding = "utf-8", index = False)
        var = f"{dataset}_{outcome}"
        globals()[var] = dat
```

```python
dichotomous = ["pivot_shift_1", "pivot_shift_2", "lachman_1", "lachman_2", "graft_failure"]

df = sheets_for_analysis.copy()

for outcome in dichotomous:
    dat = df[df["outcome"] == outcome]
    dat["ai"] = dat["y1i"] 
    dat["bi"] = dat["n1i"] - dat["y1i"] 
    dat["ci"] = dat["y2i"] 
    dat["di"] = dat["n2i"] - dat["y2i"]
    
    dat.to_csv(f"../data_collection/data/{dataset}/outcomes/{outcome}.csv", encoding = "utf-8", index = False)
    dat.to_csv(f"./data/outcomes/{outcome}.csv", encoding = "utf-8", index = False)
    var = f"{dataset}_{outcome}"
    globals()[var] = dat
```

```python
def _list(input):
    import re
    output = re.sub(r"[\n\s]*(.*?),", '"\\1",\n', input)
    output = f"[{output}]"
    print(output)

_list("ai, bi, ci, di, n1i, n2i, x1i, x2i, t1i, t2i, m1i, m2i, sd1i, sd2i, xi, mi, ri, ti, fi, pi, sdi, r2i, mini, maxi, ni, yi, vi, sei,")
```

```python
table = ["id", "study", 
         "outcome", "type",
         "subgroup", "treat1", "treat2",
         "ni", "male", "female",
         "TE", "seTE", 
"n1i", # sample size of subgroup 1
"n2i", # sample size of subgroup 2
"x1i", # number of events of subgroup 1
"x2i", # number of events of subgroup 2
"t1i", # 
"t2i", # 
"m1i", # mean of subgroup 1
"m2i", # mean of subgroup 2
"sd1i", # standard deviation of subgroup 2
"sd2i", # standard deviation of subgroup 2
"xi", # event
"mi", # mean
"ri", 
"ti",
"fi",
"pi",
"sdi",
"r2i",
"mini",
"maxi",
"ni",
"yi",
"vi",
"sei",
]
```

```python

```
