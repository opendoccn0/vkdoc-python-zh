# 网关测试信用卡将无法通过此验证

def cardLuhnChecksumIsValid(card_number):

""" 检查卡号是否通过 Luhn mod-10 校验和 """

sum = 0

num_digits = len(card_number)

oddeven = num_digits & 1

for count in range(0, num_digits):

digit = int(card_number[count])

if not (( count & 1 ) ^ oddeven ):

digit = digit * 2

if digit > 9:

digit = digit - 9

sum = sum + digit

return ( (sum % 10) == 0 )

class CheckoutForm(forms.ModelForm):

def __init__(self, *args,* *kwargs):

super(CheckoutForm, self).__init__(*args,* *kwargs)



