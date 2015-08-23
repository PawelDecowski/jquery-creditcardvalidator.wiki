# Trie data structure

https://en.wikipedia.org/wiki/Trie

## Sample implementation

```CoffeeScript
class Trie
  constructor: ->
    @trie = {}
  
  push: (value) ->
    value = value.toString()
    
    obj = @trie
           
    for char, i in value.split('')
      if not obj[char]?
        if i == (value.length - 1)
          obj[char] = null
        else
          obj[char] = {}
      
      obj = obj[char]
        
  find: (value) ->
    value = value.toString()
    
    obj = @trie
           
    for char, i in value.split('')
      if obj.hasOwnProperty char
        if obj[char] == null
          return true
      else
        return false
      
      obj = obj[char]      
    
class Range
  constructor: (@trie) ->
    if @trie.constructor != Trie
      throw 'Range constructor requires a Trie parameter'
      
  @rangeWithString: (ranges) ->
    if typeof ranges != 'string'
      throw 'rangeWithString requires a string parameter'
      
    ranges = ranges.replace(/ /g, '')
   
    ranges = ranges.split ','  
    
    trie = new Trie
    
    for range in ranges
      if r = range.match /^(\d+)-(\d+)$/
        for n in [r[1]..r[2]]
          trie.push +n
      else if range.match /^\d+$/
          trie.push +range
      else
        throw "Invalid range '#{r}'"
        
    console.log trie.trie
    
    new Range trie
  
  match: (number) ->
    return @trie.find(number)
```