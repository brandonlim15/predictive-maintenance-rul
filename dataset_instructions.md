# nasa cmapss dataset instructions

this project uses the nasa cmapss turbofan engine degradation dataset.

## download
the dataset can be downloaded from nasa’s prognostics data repository.
extract the files locally after downloading.

## files used (initial scope)
- train_fd001.txt
- test_fd001.txt
- rul_fd001.txt

## directory structure
place the raw files in:

data/raw/
  train_fd001.txt
  test_fd001.txt
  rul_fd001.txt

raw data is excluded from version control via .gitignore.
