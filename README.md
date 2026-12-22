# Distilbert

distillation learning 

teacher:"google-bert/bert-base-uncased")

student:BertConfig(vocab_size = bert_tokenizer.vocab_size, hidden_size = 128, num_hidden_layers = 2, num_attention_heads = 4, intermediate_size = 512, max_position_embeddings = 128, devicee = "cuda")

dataset: "wikitext"
