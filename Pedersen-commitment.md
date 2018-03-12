# Pedersen commitment
Pedersen commitment的形式如下所示：commitment = xG + aH。其中x是我们选取的秘密因子，a是我们承诺的金额，H是由G计算得出来的，计算公式是
 H = to_point(SHA256(ENCODE(G)))。
commitment的检查也非常简单，只需检查Inputs的和等于Outputs的和.问题是当某些输出为负数的时候，总和相加减仍能归0,比如：(1 + 1) - (-5 + 7) == 0。意思是：有人花费了两个比特币，他们丢掉了一个'-5'比特币，还有一个7比特币输出，这显然是不允许的。为了杜绝这种情况的产生，我们必须证明输出是在一定的范围之内，也就是range proof。
# 比特币中的Pedersen commitment
在比特币中有input commitments和output commitments,网络只需验证input commitments的和==output commitments和。
# 门罗币中的Pedersen commitment
在