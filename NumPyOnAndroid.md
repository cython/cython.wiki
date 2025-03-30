from kivy.app import App
from kivy.uix.boxlayout import BoxLayout
from kivy.uix.label import Label
from kivy.uix.textinput import TextInput
from kivy.uix.button import Button

class ProfitCalculatorApp(App):
    def build(self):
        layout = BoxLayout(orientation="vertical", padding=10, spacing=10)

        self.product_cost = TextInput(hint_text="产品采购成本（元）")
        self.sale_price = TextInput(hint_text="产品销售价格（元）")
        self.return_rate = TextInput(hint_text="退货率（例如20%输入0.2）")
        self.result_label = Label(text="结果将显示在这里")

        calculate_button = Button(text="计算")
        calculate_button.bind(on_press=self.calculate_profit)

        layout.add_widget(Label(text="盈亏计算器"))
        layout.add_widget(self.product_cost)
        layout.add_widget(self.sale_price)
        layout.add_widget(self.return_rate)
        layout.add_widget(calculate_button)
        layout.add_widget(self.result_label)

        return layout

    def calculate_profit(self, instance):
        try:
            product_cost = float(self.product_cost.text)
            sale_price = float(self.sale_price.text)
            return_rate = float(self.return_rate.text)

            actual_income = sale_price * (1 - return_rate)
            total_cost = product_cost
            profit = actual_income - total_cost

            result = f"实际收入：{actual_income:.2f}元\n"
            result += f"总成本：{total_cost:.2f}元\n"
            result += f"利润：{profit:.2f}元\n"
            if profit >= 0:
                result += "恭喜！该定价方案可以赚钱且不亏本。"
            else:
                result += "警告：当前定价方案会导致亏损，请调整售价或降低成本。"

            self.result_label.text = result
        except ValueError:
            self.result_label.text = "请输入有效的数字！"

if __name__ == "__main__":
    ProfitCalculatorApp().run()