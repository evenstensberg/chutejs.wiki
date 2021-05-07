The architecture is as follows:


A Runner, split up in threads. Each thread consume an address space. An address space is a section of the application css. In React, this could be a container. Each address space have a test file or multiple test files. In concept, this would translate to components. 


Runner -> Thread
               -> Address Space 
                   -> Suite

Alternative: Using Jest, extend their matchers. Use regexp to search for tests, use cache with this to cache used files and their differences. Maybe jest-hastemap.



## React

React component gets converted to string. Use sourcemap to locate which component needs to change. Maybe this is best done through the browser?