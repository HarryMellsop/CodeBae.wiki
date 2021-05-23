The transformer model forms the heart of CodeBae.  It's architecture is based on GPT, and the model code itself was ported from an offering of CS224N.

### Environment

Make sure you're using the virtual environment whenever you interact with the model.  From the `/backend` directory,

```
source venv/bin/activate
```

(To create this virtual environment from requirements, follow the Backend Documentation instructions and become acquainted with the main backend codebase)

### Obtaining the Data

```
cd models/transformer
python data/get_datasets.py --download --preprocess
```

This command will download and extract the relevant datasets.