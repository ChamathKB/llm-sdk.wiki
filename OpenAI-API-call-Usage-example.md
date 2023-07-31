### OpenAI API call Usage examples
Replace 'API_KEY' with your actual OpenAI/Huggingface API key

```
apikey = ENV['OPENAI_API_KEY']
client = LlmLib::OpenAIClient.new(apikey)

prompt = "Once upon a time"
max_tokens = 100
response = client.chat_gpt_call(prompt, 
                        max_tokens)
puts response
```