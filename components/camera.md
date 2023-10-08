# Too many requests laravel的坑
::: warning 
注意位置App/Http/Kernel.php

        'api' => [
//            'throttle:1800,1',
          
            'bindings',
        ],
        一分钟访问接口超过1800就只报错，注释就好了。
:::

