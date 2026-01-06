# Omni-AutoThink

Note that this is a demo page for Anonymous review. We will update the model weights after the anonymous period has ended.


## Data

The evaluation benchmark can refer to the huggingface repo

## Usage

- Step 1: download our model from huggingface

- Step 2: prepare your evaluation data as the json format

- Step 3:
```
input_json='test.json'
output_json='output.json'
python infer.py --num-gpus 8 --model-path $model_path --input-file $input_json --output-file $output_json
```

Note that, you can change the num-gpus based on your machine.


## License
The code is under the MIT license.
