# Модификация стандартной заметки агентства о принятии закона Совфедом на заметку о подписании закона президентом
text = """ """

paragraphs = text.split("\n")
s1 = "Совфед одобрил"
s2 = "Совет Федерации утвердил"
s3 = "одобрен Советом Федерации"

s4 = " - Совет Федерации на заседании в среду"
s5 = "СОВФЕД"

b3 = "\nПутин подписал " + paragraphs[3]
# Модификация конкретного абзаца (например, изменим вторую мысль)
b4 = "\nМосква. - Президент РФ Владимир Путин подписал " + paragraphs[4].strip("Москва") + "\\nДокумент опубликован на официальном портале правовой информации."
#Заг:
if s1 or s2 or s3 in paragraphs[3]:
    paragraphs[3] = b3.replace(s1 or s2 or s3, '')
    paragraphs[3] = paragraphs[3].strip(s3)
else:
    paragraphs[3] = b3 + paragraphs[3]
# Первая строка:
if s4 in paragraphs[4]:
    paragraphs[4] = b4.replace(s4, '')
else:
    paragraphs[4] = b4 + paragraphs[4]
# Лид:
if s5 in paragraphs[0]:
    paragraphs[0] = paragraphs[0][:7] + paragraphs[0][14:]

paragraphs[1] = ''
paragraphs[2] = ''

paragraphs[-1] = "1пг"


final_text = "\n".join(paragraphs)

# Выводим результат
print(final_text)
