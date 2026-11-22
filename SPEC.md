# Flashcard Study App

## Product overview

The app helps students study and review concepts with flashcards they create. Students can save multiple flashcard decks under each class and track how much of the class material they’ve mastered.

## Visual direction

Use white (`#FFFFFF`) as the primary background for screens and cards. Use deep blue (`#22577A`) for headings and primary controls, teal (`#38A3A5`) for selection and progress, and the three greens (`#57CC99`, `#80ED99`, `#C7F9CC`) for success indicators and light highlights. [Coolors palette](https://coolors.co/22577a-38a3a5-57cc99-80ed99-c7f9cc)

## Acceptance criteria

1. **Create classes.** A student can create and open multiple named classes from the class list.
2. **Organize decks by class.** A student can save multiple named decks in each class. Opening a class shows the decks assigned to it.
3. **Create flashcards.** A student can save a card with a text prompt and answer. A blank prompt or answer prevents saving and shows which field needs attention.
4. **Manage study material.** A student can rename classes and decks, edit card text, and delete a card after confirming. Updated content appears in subsequent reviews.
5. **Review a deck.** A review shows one card at a time from the selected deck. The prompt appears first, and the answer appears when the student chooses to reveal it. An empty deck offers a way to add a card.
6. **Rate recall.** After revealing an answer, the student can select **Got it** or **Still learning**. The rating is saved immediately and replaces the card’s previous rating.
7. **See session progress.** During review, the student can see the current card number and total cards. A completed session shows how many cards received each rating.
8. **Track class mastery.** Each class shows the number and percentage of its saved cards whose latest rating is **Got it**, across all decks. Unreviewed cards count toward the total. Three mastered cards out of five display as **3 of 5 mastered (60%)**. A class with zero cards displays **No cards yet**.
9. **Keep saved work.** After closing and reopening the app, the student can find their classes, decks, cards, and latest ratings, with mastery reflecting those saved ratings.
10. **Apply the palette.** Class, deck, and review screens use white as the primary surface and the supplied colors as highlights. Progress and mastery states include text labels so they can be understood without relying on color.
