When you try load your data.yml (dumped with `rake db:data:dump` on ruby 1.9.3) on ruby 2.x, you can meet with such problem:

````sh
  ArgumentError: invalid value for Integer(): 
````

This problem caused by this issue - https://github.com/tenderlove/psych/issues/189

You can solve this problem, just added `gem 'psych', '~> 2.0.6'` to your Gemfile.