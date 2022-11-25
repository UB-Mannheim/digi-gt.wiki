## Training

Trained models are available from https://ub-backup.bib.uni-mannheim.de/~stweil/tesstrain/kraken/digi-gt/.

### Vorbereitung für das Training

Die für das Training benötigten Bilddateien können so abgerufen werden:
```
for ppn in PPN*; do (cd $ppn; wget $(git grep externalRef .|sed s/.*externalRef=.//|sed s/jpg.*/jpg/)); done
```

### Training mit Kraken

Für das Nachtraining wird [`austriannewspapers.mlmodel`](https://github.com/UB-Mannheim/AustrianNewspapers/wiki/Training-with-Kraken) als Ausgangsbasis verwendet:

```
(venv3.9) $ time nice ketos train -f page -i ~/.config/kraken/austriannewspapers.mlmodel -o luther -d cuda:0 --lag 20 -r 0.0001 -B 1 -w 0 -s '[1,120,0,1 Cr3,13,32 Do0.1,2 Mp2,2 Cr3,13,32 Do0.1,2 Mp2,2 Cr3,9,64 Do0.1,2 Mp2,2 Cr3,9,64 Do0.1,2 S1(1x0)1,3 Lbx200 Do0.1,2 Lbx200 Do.1,2 Lbx200 Do]' --resize add */*.xml
WARNING:root:Torch version 1.12.0+cu113 has not been tested with coremltools. You may run into unexpected errors. Torch 1.10.2 is the most recent version that has been tested.
[07/26/22 13:10:54] WARNING  Text line "" is empty after transformations                                                                                                                            train.py:351
                    WARNING  Text line "" is empty after transformations                                                                                                                            train.py:351
                    WARNING  Text line "" is empty after transformations                                                                                                                            train.py:351
                    WARNING  Text line "" is empty after transformations                                                                                                                            train.py:351
                    WARNING  Text line "" is empty after transformations                                                                                                                            train.py:351
                    WARNING  Text line "" is empty after transformations                                                                                                                            train.py:351
                    WARNING  Text line "" is empty after transformations                                                                                                                            train.py:351
                    WARNING  Text line "" is empty after transformations                                                                                                                            train.py:351
                    WARNING  Text line "" is empty after transformations                                                                                                                            train.py:351
                    WARNING  Text line "" is empty after transformations                                                                                                                            train.py:351
                    WARNING  Text line "" is empty after transformations                                                                                                                            train.py:351
                    WARNING  Text line "" is empty after transformations                                                                                                                            train.py:351
                    WARNING  Text line "" is empty after transformations                                                                                                                            train.py:351
                    WARNING  Text line "" is empty after transformations                                                                                                                            train.py:351
                    WARNING  Text line "" is empty after transformations                                                                                                                            train.py:351
                    WARNING  Text line "" is empty after transformations                                                                                                                            train.py:351
                    WARNING  Text line "" is empty after transformations                                                                                                                            train.py:351
                    WARNING  Text line "" is empty after transformations                                                                                                                            train.py:351
                    WARNING  Text line "" is empty after transformations                                                                                                                            train.py:351
                    WARNING  Text line "" is empty after transformations                                                                                                                            train.py:351
                    WARNING  Text line "" is empty after transformations                                                                                                                            train.py:351
                    WARNING  Text line "" is empty after transformations                                                                                                                            train.py:351
                    WARNING  Text line "" is empty after transformations                                                                                                                            train.py:351
                    WARNING  Text line "" is empty after transformations                                                                                                                            train.py:351
                    WARNING  Text line "" is empty after transformations                                                                                                                            train.py:351
                    WARNING  Text line "" is empty after transformations                                                                                                                            train.py:351
                    WARNING  Text line "" is empty after transformations                                                                                                                            train.py:351
                    WARNING  Text line "" is empty after transformations                                                                                                                            train.py:351
                    WARNING  Text line "" is empty after transformations                                                                                                                            train.py:351
                    WARNING  Text line "" is empty after transformations                                                                                                                            train.py:351
                    WARNING  Text line "" is empty after transformations                                                                                                                            train.py:351
                    WARNING  Text line "" is empty after transformations                                                                                                                            train.py:351
                    WARNING  Text line "" is empty after transformations                                                                                                                            train.py:351
                    WARNING  Text line "" is empty after transformations                                                                                                                            train.py:351
                    WARNING  Text line "" is empty after transformations                                                                                                                            train.py:351
Trainer already configured with model summary callbacks: [<class 'pytorch_lightning.callbacks.rich_model_summary.RichModelSummary'>]. Skipping setting a default `ModelSummary` callback.
GPU available: True, used: True
TPU available: False, using: 0 TPU cores
IPU available: False, using: 0 IPUs
HPU available: False, using: 0 HPUs
`Trainer(val_check_interval=1.0)` was configured so validation will run at the end of the training epoch..
LOCAL_RANK: 0 - CUDA_VISIBLE_DEVICES: [0]
┏━━━━┳━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━┓
┃    ┃ Name      ┃ Type                     ┃ Params ┃
┡━━━━╇━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━┩
│ 0  │ net       │ MultiParamSequential     │  4.1 M │
│ 1  │ net.C_0   │ ActConv2D                │  1.3 K │
│ 2  │ net.Do_1  │ Dropout                  │      0 │
│ 3  │ net.Mp_2  │ MaxPool                  │      0 │
│ 4  │ net.C_3   │ ActConv2D                │ 40.0 K │
│ 5  │ net.Do_4  │ Dropout                  │      0 │
│ 6  │ net.Mp_5  │ MaxPool                  │      0 │
│ 7  │ net.C_6   │ ActConv2D                │ 55.4 K │
│ 8  │ net.Do_7  │ Dropout                  │      0 │
│ 9  │ net.Mp_8  │ MaxPool                  │      0 │
│ 10 │ net.C_9   │ ActConv2D                │  110 K │
│ 11 │ net.Do_10 │ Dropout                  │      0 │
│ 12 │ net.S_11  │ Reshape                  │      0 │
│ 13 │ net.L_12  │ TransposedSummarizingRNN │  1.9 M │
│ 14 │ net.Do_13 │ Dropout                  │      0 │
│ 15 │ net.L_14  │ TransposedSummarizingRNN │  963 K │
│ 16 │ net.Do_15 │ Dropout                  │      0 │
│ 17 │ net.L_16  │ TransposedSummarizingRNN │  963 K │
│ 18 │ net.Do_17 │ Dropout                  │      0 │
│ 19 │ net.O_18  │ LinSoftmax               │ 86.2 K │
└────┴───────────┴──────────────────────────┴────────┘
Trainable params: 4.1 M                                                                                                                                                                                         
Non-trainable params: 0                                                                                                                                                                                         
Total params: 4.1 M                                                                                                                                                                                             
Total estimated model params size (MB): 16                                                                                                                                                                      
stage 0/∞  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:09:02 val_accuracy: 0.00000  early_stopping: 0/20 0.00000
stage 1/∞  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:08:59 val_accuracy: 0.00000  early_stopping: 1/20 0.00000
stage 2/∞  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:08:58 val_accuracy: 0.94519  early_stopping: 0/20 0.94519
stage 3/∞  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:08:58 val_accuracy: 0.97339  early_stopping: 0/20 0.97339
stage 4/∞  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:08:53 val_accuracy: 0.98203  early_stopping: 0/20 0.98203
stage 5/∞  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:08:56 val_accuracy: 0.98459  early_stopping: 0/20 0.98459
stage 6/∞  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:08:58 val_accuracy: 0.98707  early_stopping: 0/20 0.98707
stage 7/∞  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:08:58 val_accuracy: 0.98749  early_stopping: 0/20 0.98749
stage 8/∞  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:08:54 val_accuracy: 0.98832  early_stopping: 0/20 0.98832
stage 9/∞  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:08:56 val_accuracy: 0.98880  early_stopping: 0/20 0.98880
stage 10/∞ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:08:56 val_accuracy: 0.98915  early_stopping: 0/20 0.98915
stage 11/∞ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:08:57 val_accuracy: 0.98998  early_stopping: 0/20 0.98998
stage 12/∞ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:08:55 val_accuracy: 0.98998  early_stopping: 1/20 0.98998
stage 13/∞ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:08:54 val_accuracy: 0.99012  early_stopping: 0/20 0.99012
stage 14/∞ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:08:57 val_accuracy: 0.98942  early_stopping: 1/20 0.99012
stage 15/∞ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:09:01 val_accuracy: 0.98998  early_stopping: 2/20 0.99012
stage 16/∞ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:08:54 val_accuracy: 0.99012  early_stopping: 3/20 0.99012
stage 17/∞ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:08:53 val_accuracy: 0.99108  early_stopping: 0/20 0.99108
stage 18/∞ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:08:52 val_accuracy: 0.99012  early_stopping: 1/20 0.99108
stage 19/∞ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:08:53 val_accuracy: 0.99060  early_stopping: 2/20 0.99108
stage 20/∞ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:08:53 val_accuracy: 0.99025  early_stopping: 3/20 0.99108
stage 21/∞ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:08:59 val_accuracy: 0.99108  early_stopping: 4/20 0.99108
stage 22/∞ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:09:06 val_accuracy: 0.99122  early_stopping: 0/20 0.99122
stage 23/∞ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:09:07 val_accuracy: 0.99067  early_stopping: 1/20 0.99122
stage 24/∞ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:09:07 val_accuracy: 0.99115  early_stopping: 2/20 0.99122
stage 25/∞ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:09:06 val_accuracy: 0.99150  early_stopping: 0/20 0.99150
stage 26/∞ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:09:12 val_accuracy: 0.99108  early_stopping: 1/20 0.99150
stage 27/∞ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:09:05 val_accuracy: 0.99164  early_stopping: 0/20 0.99164
stage 28/∞ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:09:06 val_accuracy: 0.99115  early_stopping: 1/20 0.99164
stage 29/∞ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:09:06 val_accuracy: 0.99108  early_stopping: 2/20 0.99164
stage 30/∞ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:09:07 val_accuracy: 0.99108  early_stopping: 3/20 0.99164
stage 31/∞ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:09:04 val_accuracy: 0.99046  early_stopping: 4/20 0.99164
stage 32/∞ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:09:16 val_accuracy: 0.99060  early_stopping: 5/20 0.99164
stage 33/∞ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:09:05 val_accuracy: 0.99108  early_stopping: 6/20 0.99164
stage 34/∞ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:09:05 val_accuracy: 0.99032  early_stopping: 7/20 0.99164
stage 35/∞ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:09:05 val_accuracy: 0.99081  early_stopping: 8/20 0.99164
stage 36/∞ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:09:06 val_accuracy: 0.99074  early_stopping: 9/20 0.99164
stage 37/∞ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:09:12 val_accuracy: 0.99143  early_stopping: 10/20 0.99164
stage 38/∞ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:09:05 val_accuracy: 0.99122  early_stopping: 11/20 0.99164
stage 39/∞ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:09:06 val_accuracy: 0.99136  early_stopping: 12/20 0.99164
stage 40/∞ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:09:04 val_accuracy: 0.99053  early_stopping: 13/20 0.99164
stage 41/∞ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:09:05 val_accuracy: 0.99150  early_stopping: 14/20 0.99164
stage 42/∞ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:09:09 val_accuracy: 0.99081  early_stopping: 15/20 0.99164
stage 43/∞ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:09:07 val_accuracy: 0.99115  early_stopping: 16/20 0.99164
stage 44/∞ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:09:05 val_accuracy: 0.99101  early_stopping: 17/20 0.99164
stage 45/∞ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:09:12 val_accuracy: 0.99039  early_stopping: 18/20 0.99164
stage 46/∞ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:09:08 val_accuracy: 0.99081  early_stopping: 19/20 0.99164
stage 47/∞ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2923/2923 0:00:00 0:09:04 val_accuracy: 0.99053  early_stopping: 20/20 0.99164
Moving best model luther_27.mlmodel (0.9916366934776306) to luther_best.mlmodel

real    434m24.629s
user    2223m15.756s
sys     6780m50.936s
```

Stage 22 and later stages took more time because another Kraken training for `reichsanzeiger-gt` was started and running parallel.