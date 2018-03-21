# There are all shells for this example. 
   Note that the training process and the evaluation process are run in two process
##  Process Data 
python build_mscoco_data.py --train_image_dir="/Users/liuyue/img2txt/data/mscoco/raw-data/train2014" \
  --val_image_dir="/Users/liuyue/img2txt/data/mscoco/raw-data/val2014" \
  --train_captions_file="/Users/liuyue/img2txt/data/mscoco/raw-data/annotations/captions_train2014.json" \
  --val_captions_file="/Users/liuyue/img2txt/data/mscoco/raw-data/annotations/captions_val2014.json" \
  --output_dir="/Users/liuyue/img2txt/data/mscoco" \
  --word_counts_output_file="/Users/liuyue/img2txt/data/mscoco//word_counts.txt" \

## Train Model Process 
  bazel-bin/im2txt/train \
  --input_file_pattern="/Users/liuyue/img2txt/data/mscoco/train-?????-of-00256" \
  --inception_checkpoint_file="/Users/liuyue/img2txt/data/inception_v3.ckpt" \
  --train_dir="/Users/liuyue/img2txt/model/train" \
  --train_inception=false \
  --number_of_steps=1000
## 
  bazel-bin/im2txt/evaluate \
  --input_file_pattern="/Users/liuyue/img2txt/data/mscoco/val-?????-of-00004" \
  --checkpoint_dir="/Users/liuyue/img2txt/model/train" \
  --eval_dir="/Users/liuyue/img2txt/model/eval" \
  --num_eval_examples=200 \
  --min_global_step=100


tensorboard --logdir="/Users/liuyue/img2txt/model/"



python im2txt/run_inference.py \
  --checkpoint_path=/Users/liuyue/img2txt/model/train \
  --vocab_file=/Users/liuyue/img2txt/data/mscoco/word_counts.txt \
  --input_files=/Users/liuyue/img2txt/data/mscoco/raw-data/val2014/COCO_val2014_000000224477.jpg