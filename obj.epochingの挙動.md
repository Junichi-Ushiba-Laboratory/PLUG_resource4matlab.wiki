obj.epoching(flagID,leftSec,rightSec)
input :
- flagID : どのflagに切り替わった瞬間をとるかの指定
- leftSec : 切り替わった瞬間の前何秒間を切り出すかの指定
- rightSec : 切り替わった瞬間の後何秒間を切り出すかの指定
output : 
- 脳波データの格納先 : obj.eeg.epoched.filterd.C3など　(time*trial配列として格納)
- インピーダンスデータの格納先 : obj.imp.epoched(time*trial配列として格納)
- 加速度データの格納先 : obj.acc.epoched(time*trial配列として格納)
