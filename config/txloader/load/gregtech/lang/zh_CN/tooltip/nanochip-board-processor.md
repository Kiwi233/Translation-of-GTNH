#include:gregtech:nanochip-module
通过在{aqua:浸洗液}中清洁，处理你的基板{yellow:电路组件}
{hr}
每秒会尝试使用提供的{aqua:浸洗液}填满内部流体储罐
内部流体储罐容量为{dark_aqua:{var:capacity}{L}}，机器工作时流体至少要达到半满
运行配方会逐渐提升内部流体的含杂度，存储的流体越多，含杂度提升得越慢
在GUI中设置排空阈值，可自动排出内部流体以供处理，默认阈值为{aqua:{var:flush}%}
向纳米芯片红石输入端口提供红石信号会自动排空流体储罐
手动与自动排空都需要一个输出仓
{hr}
含杂度{aqua:(y%)}会影响模块的效率：
{aqua:0%-{var:low}%} - {green:时长修正 = {var:low_base}% + ({var:low_slope} * y%)}
{aqua:{var:low}%-{var:high}%} - 默认行为
{aqua:{var:high}%-100%} - {dark_red:时长修正 = 100% + (2% * y%)}
{hr}
{light_purple:{italic:先湿为敬}}
