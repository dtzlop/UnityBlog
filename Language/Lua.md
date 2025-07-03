# 1. Lua面向对象设计：元表实现继承和多态
`\u200B`\u200B`\u200Blua
local BaseClass = {}
BaseClass.__index = BaseClass

function BaseClass:new(name)
local obj = setmetatable({}, self)
obj.name = name or "base"
return obj
end

function BaseClass:PrintName()
print("BaseClass: " .. self.name)
end

local SubClass = setmetatable({}, BaseClass)
SubClass.__index = SubClass

function SubClass:new(name, level)
local obj = BaseClass.new(self, name)
obj.level = level or 1
return obj
end

function SubClass:PrintName()
print("SubClass: " .. self.name .. ", level=" .. self.level)
end

local base = BaseClass:new("base_obj")
base:PrintName() -- BaseClass: base_obj

local sub = SubClass:new("sub_obj", 10)
sub:PrintName() -- SubClass: sub_obj, level=10
`\u200B`\u200B`\u200B

# 2. 绑定C#接口并优化跨语言调用性能
`\u200B`\u200B`\u200Blua
local player = CS.Player()
local damageFunc = player.Damage -- 缓存方法，避免多次查找

for i=1,10 do
damageFunc(player, 10) -- 调用时带self参数
end

-- 另外使用delegate绑定事件，减少委托创建
`\u200B`\u200B`\u200B

# 3. Lua协程+Unity协程混合异步设计
`\u200B`\u200B`\u200Blua
function WaitSeconds(seconds)
local co = coroutine.running()
CS.UnityEngine.MonoBehaviour.StartCoroutine(CS.UnityEngine.WaitForSeconds(seconds))
coroutine.yield()
end

function AttackSequence()
print("开始攻击")
WaitSeconds(0.5)
print("攻击释放")
end

coroutine.wrap(AttackSequence)()
`\u200B`\u200B`\u200B
