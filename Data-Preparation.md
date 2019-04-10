
```
kaggle competitions download -c freesound-audio-tagging-2019
unzip train_curated.zip -d train_curated
unzip train_noisy.zip -d train_noisy
unzip test.zip -d test


```

### Structure
```
input/train_curated.csv
input/train_noisy.csv
input/sample_submission.csv

input/train_curated/  ... 4970 files
  ['../input/train_curated/9ccc7f41.wav',
   '../input/train_curated/cce570d7.wav',
    ...

input/train_noisy/  ... 19815 files
   ['../input/train_noisy/b712488c.wav', 
    '../input/train_noisy/e30b00ea.wav',
    ...

input/test/  ... 1120 files
   ['../input/test/12d8c07f.wav',
    '../input/test/3e5ce660.wav',
    ...
```