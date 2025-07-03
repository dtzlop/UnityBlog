📘 Lua 重点语法汇总


## 1. 变量与类型

-- Lua 只有一种数值类型：number（默认双精度）
a = 10
b = "hello"
c = true
d = nil  -- 代表无值

-- 类型判断
print(type(a))  --> number


## 2. 表（Table）：核心数据结构（数组、字典、对象）

-- 数组用法（下标从1开始）
arr = {1, 2, 3}
print(arr[1])  -- 输出1

-- 字典用法（key-value）
person = {name = "Tom", age = 20}
print(person.name)   -- Tom
print(person["age"]) -- 20

-- 动态添加字段
person.gender = "male"


## 3. 控制结构

-- 条件
if a > 10 then
    print("大于10")
elseif a == 10 then
    print("等于10")
else
    print("小于10")
end

-- 循环
for i = 1, 5 do
    print(i)
end

while a < 20 do
    a = a + 1
end

repeat
    a = a - 1
until a == 10


## 4. 函数与多返回值

function add(x, y)
    return x + y, x - y
end

a, b = add(5, 3)
print(a, b)  --> 8 2

-- 匿名函数
func = function(x) return x * x end
print(func(4))  --> 16


## 5. 作用域与闭包

-- 局部变量
local x = 10

-- 闭包
function outer()
    local a = 5
    return function() print(a) end
end

f = outer()
f() -- 输出5


## 6. 元表与运算符重载

-- 设置元表
mt = {}
t = {}
setmetatable(t, mt)

-- 运算符重载（加法）
mt.__add = function(a, b)
    return {x = a.x + b.x}
end

a = {x = 1}
b = {x = 2}
setmetatable(a, mt)
setmetatable(b, mt)

c = a + b
print(c.x)  -- 输出3


## 7. 模块与require

-- mymodule.lua
local M = {}
function M.sayHello()
    print("Hello!")
end
return M

-- 使用
local mod = require("mymodule")
mod.sayHello()


## 8. 面向对象写法（模拟）

-- 类定义
Person = {}
Person.__index = Person

function Person:new(name)
    local obj = setmetatable({}, self)
    obj.name = name
    return obj
end

function Person:say()
    print("Hi, I am " .. self.name)
end

-- 实例化
p = Person:new("Tom")
p:say()


## 9. 其他

-- 可变参数
function printArgs(...)
    local args = {...}
    for i,v in ipairs(args) do print(v) end
end

printArgs(1, "a", true)
