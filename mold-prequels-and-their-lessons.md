# mold prequels and their lessons
Since my first computer related job as a sys-admin during university, I've had several mold like sys-config setups. mold is the first sys-config tool I've written that is decoupled from my personal configuration files, it is also my first non-bash sys-conf tool. Below are links to a few of my previous config projects that made it to Github. dot-cli, dot, and config were the most influential on mold. One of the big lessons I from learned those projects was to not add so much complexity. For instance, I felt the ability to have OS (uname -s) and $USER specific configurations ended up being too much work to maintain. My intention for making a sys-config tool is remove complexity in my working environment, so that I can have a smoother workflow on my other programming projects. The over-complexity lesson led me to my most recent project [dot.plugin.sh](https://github.com/lawnjunk/config/blob/master/plugin/dot.plugin.sh) which for the most part worked wonderfully for me. Its downfall was that BASH is a wonderful shell but is not a wonderful programming language. When I've wanted to add or modify features Its been a total pain. I think that mold will not only be much more useful than its predecessors but also much easier to maintain. 

* 2018 - https://github.com/lawnjunk/config
* 2017 - https://github.com/lawnjunk/dot
* 2016 - https://github.com/lawnjunk/dot-cli 
* 2015 - https://github.com/lawnjunk/dotfiles
* 2015 - https://github.com/lawnjunk/dotdot
* pre-2015- 2015 - https://github.com/lawnjunk/arch-dotfiles