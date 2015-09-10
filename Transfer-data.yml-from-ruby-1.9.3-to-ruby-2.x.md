### Use case

* You dump data.yml with `rake db:data:dump` on ruby 1.9.3
* You try to load dumped data.yml on ruby 2.x
* Rake task falls with error:

````sh
  ArgumentError: invalid value for Integer(): 
````

### Cause of the issue

https://github.com/tenderlove/psych/issues/189

### Possible solution

Add `gem 'psych', '~> 2.0.6'` to your Gemfile.
