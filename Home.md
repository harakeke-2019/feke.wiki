Welcome to the feke wiki!

Please update as needed
Output from localhost:3000/api/v1/category
```js
[
    {
        "id": 1,
        "name": "family"
    },
    {
        "id": 2,
        "name": "food"
    },
    {
        "id": 3,
        "name": "greetings"
    },
    {
        "id": 4,
        "name": "numbers"
    },
    {
        "id": 5,
```
output of localhost:3000/api/v1/category/food
```js
[
    {
        "id": 16,
        "category_id": 2,
        "english": "Coconut crab",
        "niuean": "Uga",
        "name": "food"
    },
    {
        "id": 17,
        "category_id": 2,
        "english": "Orange",
        "niuean": "Fua moli",
        "name": "food"
    },
    {
        "id": 18,
        "category_id": 2,
        "english": "Raw fish",
        "niuean": "Ota",
        "name": "food"
    },
    {
        "id": 19,
        "category_id": 2,
        "english": "Lemon",
        "niuean": "Fua tipolo",
        "name": "food"
    },
    {
        "id": 20,
        "category_id": 2,
        "english": "Watermelon",
        "niuean": "Fua meleni",
        "name": "food"
    },
    {
        "id": 21,
        "category_id": 2,
        "english": "Passionfruit",
        "niuean": "Fua vine",
        "name": "food"
    },
    {
        "id": 22,
        "category_id": 2,
        "english": "Coconut loaf",
        "niuean": "Pitako",
        "name": "food"
    },
    {
        "id": 23,
        "category_id": 2,
        "english": "Cake",
        "niuean": "Keke",
        "name": "food"
    },
    {
        "id": 24,
        "category_id": 2,
        "english": "Mango",
        "niuean": "Fua mago",
        "name": "food"
    },
    {
        "id": 25,
        "category_id": 2,
        "english": "Baked taro and pawpaw dish",
        "niuean": "Takihi",
        "name": "food"
    },
    {
        "id": 26,
        "category_id": 2,
        "english": "Sausage",
        "niuean": "Tosisi",
        "name": "food"
    },
    {
        "id": 27,
        "category_id": 2,
        "english": "Coconut",
        "niuean": "Fua niu",
        "name": "food"
    },
    {
        "id": 28,
        "category_id": 2,
        "english": "Cabbage",
        "niuean": "Kapisi",
        "name": "food"
    },
    {
        "id": 29,
        "category_id": 2,
        "english": "Cheese",
        "niuean": "Siisi",
        "name": "food"
    },
    {
        "id": 30,
        "category_id": 2,
        "english": "Lollies",
        "niuean": "Lole",
        "name": "food"
    },
    {
        "id": 31,
        "category_id": 2,
        "english": "Egg",
        "niuean": "Fua",
        "name": "food"
    },
    {
        "id": 32,
        "category_id": 2,
        "english": "Kumara",
        "niuean": "Timala",
        "name": "food"
    },
    {
        "id": 33,
        "category_id": 2,
        "english": "Coffee",
        "niuean": "Kofe",
        "name": "food"
    },
    {
        "id": 34,
        "category_id": 2,
        "english": "Tea",
        "niuean": "Ti",
        "name": "food"
    },
    {
        "id": 35,
        "category_id": 2,
        "english": "Cocoa",
        "niuean": "Koko",
        "name": "food"
    },
    {
        "id": 36,
        "category_id": 2,
        "english": "Banana",
        "niuean": "Futi",
        "name": "food"
    },
    {
        "id": 37,
        "category_id": 2,
        "english": "Apple",
        "niuean": "Fua apala",
        "name": "food"
    }
]
```
#119 quiz route output localhost:3000/api/v1/quiz
```js
[
    {
        "id": 1,
        "question": "How do you say father?",
        "answer": "Matua Taane",
        "option1": "Matua Taane",
        "option2": "Matua Fifine",
        "option3": "Matua",
        "option4": "Taane",
        "questions_id": 1
    },
    {
        "id": 2,
        "question": "How do you say mother?",
        "answer": "Matua Fifine",
        "option1": "Fifine",
        "option2": "Matua Fibine",
        "option3": "Matua Fifine",
        "option4": "Fifine Maua",
        "questions_id": 2
    },
    {
        "id": 3,
        "question": "How do you say lollies?",
        "answer": "Lole",
        "option1": "Lolelole",
        "option2": "inu",
        "option3": "Lomu",
        "option4": "Lole",
        "questions_id": 3
    },
    {
        "id": 4,
        "question": "How do you say cake?",
        "answer": "Keke",
        "option1": "Keikei",
        "option2": "kofe",
        "option3": "kake",
        "option4": "Keke",
        "questions_id": 4
    },
    {
        "id": 5,
        "question": "How do you say hello?",
        "answer": "Fakaalofa lahi atu",
        "option1": "Fakamofa mahi mafu",
        "option2": "Fakaalofa lahi atu",
        "option3": "lahi atu",
        "option4": "Atu lahi faka",
        "questions_id": 5
    },
    {
        "id": 6,
        "question": "How do you say goodbye?",
        "answer": "Koe kia",
        "option1": "Koe atu",
        "option2": "Koe koe",
        "option3": "Koe kia",
        "option4": "Kiakia",
        "questions_id": 6
    },
    {
        "id": 7,
        "question": "How do you say 1?",
        "answer": "Taha",
        "option1": "Ua",
        "option2": "Tasi",
        "option3": "Tahi",
        "option4": "Taha",
        "questions_id": 7
    },
    {
        "id": 8,
        "question": "How do you say 10?",
        "answer": "Hogofulu",
        "option1": "Hogofulu",
        "option2": "Hogoulu",
        "option3": "Hogofulu",
        "option4": "fulufulu",
        "questions_id": 8
    },
    {
        "id": 9,
        "question": "How do you say morning?",
        "answer": "Mogo Pogipogi",
        "option1": "Mogo Pogipogi",
        "option2": "Mongo pongi pongi",
        "option3": "Moninga",
        "option4": "Mafana",
        "questions_id": 9
    },
    {
        "id": 10,
        "question": "How do you say evening?",
        "answer": "Afiafi",
        "option1": "Afimafi",
        "option2": "Afiafi",
        "option3": "Tupou laa",
        "option4": "Pale laa",
        "questions_id": 10
    },
    {
        "id": 11,
        "question": "How do you say sad/cold?",
        "answer": "Momoko",
        "option1": "Mokomo",
        "option2": "Hoge",
        "option3": "Tatalu",
        "option4": "Momoko",
        "questions_id": 11
    },
    {
```
