# Welcome to the biotite-scripts wiki!
## This will be used for project information

Here I'll demonstrate use of a list:
* first
* second



***
'''ruby
	def generate_kmers(s, k):
		output= []
		for i in range(len(s)-k+1):
			output.append(s[i:i+k])
		return sorted(output)
'''

```ruby
require 'redcarpet'
markdown = Redcarpet.new("Hello World!")
puts markdown.to_html
```