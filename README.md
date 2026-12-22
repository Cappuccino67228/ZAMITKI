from PyQt5.QtCore import Qt
from PyQt5.QtWidgets import QApplication, QWidget, QPushButton, QHBoxLayout, QVBoxLayout, QLabel, QListWidget, QTextEdit, QLineEdit, QInputDialog
import os
import json

app = QApplication([])
main_window = QWidget()
main_window.setWindowTitle("Rozumni Zamitki")
main_window.resize(1000, 1000)

main_window.setStyleSheet("""
    QWidget {
        background-color: #FFF9FF;
        color: #51446D;
        font-family: Segoe UI;
        font-size: 14px;
    }

    QPushButton {
        background-color: #FFE1F5;
        color: #714B91;
        border: 2px solid #F5B6E9;
        border-radius: 15px;
        padding: 12px 16px;
        font-size: 14px;
        font-weight: bold;
    }

    QPushButton:hover {
        background-color: #F9C5EF;
        border: 2px solid #E99BE0;
        color: #663B88;
    }

    QPushButton:pressed {
        background-color: #ECA9DC;
        padding-top: 15px;
    }

    QPushButton:disabled {
        background-color: #F1EDF4;
        color: #B8AFC3;
        border: 2px solid #E5DCEB;
    }

    QTextEdit {
        background-color: #FFFFFF;
        color: #51446D;
        border: 2px solid #EBC5F2;
        border-radius: 18px;
        padding: 15px;
        font-size: 16px;
        selection-background-color: #F5B6E9;
    }

    QListWidget {
        background-color: #FFFFFF;
        color: #51446D;
        border: 2px solid #EBD5F4;
        border-radius: 15px;
        padding: 8px;
        outline: none;
    }

    QListWidget::item {
        padding: 10px;
        border-radius: 9px;
        margin: 2px;
    }

    QListWidget::item:selected {
        background-color: #F8C7EE;
        color: #663B88;
    }

    QListWidget::item:hover {
        background-color: #FCEBFA;
    }

    QLineEdit {
        background-color: #FFFFFF;
        color: #51446D;
        border: 2px solid #EBC5F2;
        border-radius: 12px;
        padding: 10px;
    }

    QLineEdit:focus {
        border: 2px solid #D69AEF;
    }

    QScrollBar:vertical {
        background: #FFF3FC;
        width: 10px;
        border-radius: 5px;
    }

    QScrollBar::handle:vertical {
        background: #E9B5E8;
        border-radius: 5px;
        min-height: 25px;
    }

    QScrollBar::add-line:vertical,
    QScrollBar::sub-line:vertical {
        height: 0px;
    }
""")

if os.path.exists("notes_data.json"):
    with open("notes_data.json", "r", encoding="UTF-8") as file:
        notes = json.load(file)
else:
    notes = {
        "Laskawo prosimo!" : {
            "текст": "Schaurma zaberai besplatno",
            "теги": ["замітки", "інструкція"]
        }
    }   
    with open("notes_data.json", "w", encoding="UTF-8") as file:
        json.dump(notes, file, ensure_ascii=False, indent=2)


list_notes = QListWidget()
list_notes_label = QLabel("Spisok Zamitok")

button_notes_create = QPushButton("Stvoriti Zamitku")
button_notes_del = QPushButton("Vidaliti Zamitku")
button_notes_save = QPushButton("Zberegti Zamitku")

list_tags_label = QLabel("Spisok Tegiv")
list_tags = QListWidget()
field_tag = QLineEdit()
field_tag.setPlaceholderText("Vedit teg...")
button_tag_add = QPushButton("Dodati do Zamitki")
button_tag_del = QPushButton("Vidkripitu vid Zamitki")
button_tag_search = QPushButton("Schukati Zamitku po tegu")

field_text = QTextEdit()

#Layout
layout_notes = QHBoxLayout()
col_1 = QVBoxLayout()
col_2 = QVBoxLayout()

col_1.addWidget(field_text)
col_2.addWidget(list_notes_label)
col_2.addWidget(list_notes)

row_1 = QHBoxLayout()
row_2 = QHBoxLayout()

row_1.addWidget(button_notes_create)
row_1.addWidget(button_notes_del)
row_2.addWidget(button_notes_save)

col_2.addLayout(row_1)
col_2.addLayout(row_2)

col_2.addWidget(list_tags_label)
col_2.addWidget(list_tags)
col_2.addWidget(field_tag)

row_3 = QHBoxLayout()
row_4 = QHBoxLayout()
row_3.addWidget(button_tag_add)
row_3.addWidget(button_tag_del)
row_4.addWidget(button_tag_search)

col_2.addLayout(row_3)
col_2.addLayout(row_4)

layout_notes.addLayout(col_1, stretch=2)
layout_notes.addLayout(col_2, stretch=1)

main_window.setLayout(layout_notes)

def show_note():
    key = list_notes.selectedItems()[0].text()
    print(key)
    field_text.setText(notes[key]["текст"])
    list_tags.clear()
    list_tags.addItems(notes[key]["теги"])

def add_note():
    note_name, ok = QInputDialog.getText(main_window, "Dodati Zamirku", "Vedit nazvu zamitki: ")
    if ok and note_name != "":
        notes[note_name] = {"текст" : "", "теги" : []}
        list_notes.addItem(note_name)
        list_tags.addItems(notes[note_name]["теги"])
        print(notes)

def save_note():
    if list_notes.selectedItems():
        key = list_notes.selectedItems()[0].text()
        notes[key]["текст"] = field_text.toPlainText()
        with open("notes_data.json", "w", encoding="UTF-8") as file:
            json.dump(notes, file, sort_keys=True, ensure_ascii=False, indent=2)
        print(notes)
    else:
        print("Vi ne vibrali zamitku dla zbereganya!")

def del_note():
    if list_notes.selectedItems():
        key = list_notes.selectedItems()[0].text()
        del notes[key]
        list_notes.clear()
        list_tags.clear()
        field_text.clear()
        list_notes.addItems(notes)
        with open("notes_data.json", "w", encoding="UTF-8") as file:
            json.dump(notes, file, sort_keys=True, ensure_ascii=False, indent=2)
            print(notes)
    else:
        print("Zamitka dla videlena ne vibrana")

def add_tag():
    if list_notes.selectedItems():
        key = list_notes.selectedItems()[0].text()
        tag = field_tag.text()
        if not tag in notes[key]["теги"]:
            notes[key]["теги"].append(tag)
            field_tag.clear()
        with open("notes_data.json", "w", encoding="UTF-8") as file:
            json.dump(notes, file, sort_keys=True, ensure_ascii=False, indent=2)
        print(notes)
    else:
        print("Zamitka dla dodavanya tegu ne vibrana")

def del_tag():
    if list_tags.selectedItems():
        key = list_notes.selectedItems()[0].text()
        tag = list_notes.selectedItems()[0].text()
        notes[key]["теги"].remove(tag)
        list_tags.clear()
        list_tags.addItems(notes[key]["теги"])
        with open("notes_data.json", "w", encoding="UTF-8") as file:
            json.dump(notes, file, sort_keys=True, ensure_ascii=False, indent=2)
    else:
        print("Teg dla viluchena ne vibrani")

def search_tag():
    tag = field_tag.text()
    if button_tag_search.text() == "Schukati Zamitku po tegu" and tag:
        notes_filtered = {}
        for note in notes:
            if tag in notes[note]["теги"]:
                notes_filtered[note] = notes[note]
        button_tag_search.setText("Skinuti poschuk")
        list_notes.clear()
        list_tags.clear()
        list_notes.addItems(notes_filtered)
    elif button_tag_search.text() == "Skinuti poschuk":
        field_tag.clear()
        list_notes.clear()
        list_tags.clear()
        list_notes.addItems(notes)
        button_tag_search.setText("Schukati Zamitku po tegu")


button_tag_search.clicked.connect(search_tag)
button_tag_del.clicked.connect(del_tag)
button_tag_add.clicked.connect(add_tag)
list_notes.itemClicked.connect(show_note)
button_notes_create.clicked.connect(add_note)
button_notes_del.clicked.connect(del_note)
button_notes_save.clicked.connect(save_note)
with open("notes_data.json", "r", encoding="UTF-8") as file:
    notes = json.load(file)
list_notes.addItems(notes)

main_window.show()
app.exec_()
