# 1、setTimeout定时器

例子1：  

` for(var i=1;i<=5;i++){setTimeout(); } `

> for(var i=1;i<=5;i++){
> setTimeout( function timer() {
>       console.log(i);
>     }, i*1000 );
> }

输出:427(唯一ID) 6 6 6 6 6 

页面中所有由setTimeout定义的操作，都将放在同一个**队列**中依次执行，队列的特点是：先进先出。而这个队列执行的时间，需要等待到函数调用栈清空之后才开始执行。即所有可执行代码执行完毕之后，才会开始执行由setTimeout定义的操作。而这些操作进入队列的顺序，则由设定的延迟时间来决定。
对于例子2：
> var timer = setTimeout(function() {
    > console.log('setTimeout actions.');
> }, 0);
> console.log('other actions.');

输出：other actions. setTimeout actions.
上面这个例子中，即使我们将延迟时间设置为0，它定义的操作仍然需要等待所有代码执行完毕之后才开始执行。这里的延迟时间，并非相对于setTimeout执行这一刻，而是相对于其他代码执行完毕这一刻。

