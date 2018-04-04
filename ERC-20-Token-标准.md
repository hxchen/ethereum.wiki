# 简要说明
该文主要是一个以太币智能合约的标准接口说明。
# 抽象
以下将要说明的标准允许你去实现基于智能合约的标准代币（Tokens）API提供的接口。这个标准提供了一些基本功能以用于代币（Tokens）转账，以及批准用于其他链上的第三方来使用。
# 动机
标准接口允许以太坊上的任何代币（Tokens）可以被其他程序来重新使用：包括钱包和去中心化的交换。
# 规范
# 代币(Tokens)
## 方法
注意：调用者必须处理返回方法 `returns (bool success)`返回的 `false`.调用者绝对不能认为 `false`从未返回。

### name
返回代币的名字 ，例如 “MyToken”
可选 - 该方法用来提高可用性，但是接口和其他合约不能期望这些值的呈现。

`function name() view returns (string name)`

### symbol
返回代币的符号，例如“ETH”
可选 - 该方法用来提高可用性，但是接口和其他合约不能期望这些值的呈现。

`function symbol() view returns (string symbol)`

### decimals
返回代币的精确度，例如“8”，代币最小可以是0.00000001
可选 - 该方法用来提高可用性，但是接口和其他合约不能期望这些值的呈现。

`该方法用来提高可用性，但是接口和其他合约不能期望这些值的呈现。`

### totalSupply
返回代币的总量

`function totalSupply() view returns (uint256 totalSupply)`

### balanceOf
返回地址为 _owner 账户的 账户余额

`function balanceOf(address _owner) view returns (uint256 balance)`

### transfer
将 `_value` 数量的代币转账到账户 `_to`,并且必须调用 `Transfer` 事件。如果 `_from` 账户余额不够使用的话，该函数 应该作出 `throw` 操作。

`function transfer(address _to, uint256 _value) returns (bool success)`

### transferFrom
将 `_value` 数量的代币从 `_from` 账户转账到 `_to`账户，并且必须调用 `Transfer` 事件。




