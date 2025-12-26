Завдання 1
import numpy as np
import matplotlib.pyplot as plt

# Дані
x = np.linspace(0.01, 10, 200)  # з 0.01, щоб уникнути 0^cos(0)
y = x ** np.cos(x)

# Побудова графіка
plt.plot(x, y, color='blue', linewidth=2, label='y = x^cos(x)')

# Оформлення
plt.xlabel('x')
plt.ylabel('y')
plt.title('Графік функції y = x^cos(x)')
plt.legend()
plt.grid(True)

plt.show()


Завдання 2

import csv

data = [
    ['Year', 'Ukraine', 'USA'],
    [2004, 120, 50],
    [2006, 115, 48],
    [2008, 110, 46],
    [2010, 100, 44],
    [2012, 90, 42],
    [2014, 80, 40],
    [2016, 70, 37],
    [2018, 60, 34],
    [2020, 55, 32],
    [2022, 50, 30]
]

with open('education.csv', 'w', newline='') as file:
    writer = csv.writer(file)
    writer.writerows(data)

print("Файл education.csv створено")


import csv
import matplotlib.pyplot as plt

years = []
ukraine = []
usa = []

with open('education.csv', 'r') as file:
    reader = csv.DictReader(file)
    for row in reader:
        years.append(int(row['Year']))
        ukraine.append(int(row['Ukraine']))
        usa.append(int(row['USA']))

plt.plot(years, ukraine, linewidth=2, label='Ukraine')
plt.plot(years, usa, linewidth=2, label='USA')

plt.xlabel('Рік')
plt.ylabel('Кількість дітей')
plt.title('Children out of school, primary')
plt.legend()
plt.grid(True)

plt.show()


    import csv
import matplotlib.pyplot as plt

country = input("Введіть назву країни (Ukraine або USA): ")

years = []
values = []

with open('education.csv', 'r') as file:
    reader = csv.DictReader(file)
    for row in reader:
        years.append(row['Year'])
        values.append(int(row[country]))

plt.bar(years, values)

plt.xlabel('Рік')
plt.ylabel('Значення показника')
plt.title(f'Children out of school, primary ({country})')
plt.xticks(rotation=45)

plt.show()


Завдання 3


import matplotlib.pyplot as plt

# Дані (умовні статистичні значення)
data = {
    "Відмінно": 25,
    "Добре": 40,
    "Задовільно": 20,
    "Незадовільно": 15
}

labels = list(data.keys())
sizes = list(data.values())
colors = ['gold', 'lightgreen', 'lightskyblue', 'lightcoral']

# Побудова кругової діаграми
plt.pie(
    sizes,
    labels=labels,
    colors=colors,
    autopct='%1.1f%%',
    startangle=90
)

plt.title('Розподіл учнів за рівнем успішності')
plt.axis('equal')

plt.show()




