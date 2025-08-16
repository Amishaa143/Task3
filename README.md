<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Quiz</title>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.7/dist/css/bootstrap.min.css">
</head>
<style>
        *{
        margin: 0;
    padding: 0;
    box-sizing: border-box;
}
.container{
    width: 90%;
    max-width: 500px;
    margin: 100px auto;
    padding: 3rem;
    color:#90ee90;
    border-radius: 8px ;
   background-color: rgb(51,55,50);
   display: flex;
   flex-direction: column;
}
#head1{
  color:aliceblue;
  margin-left: 20px;
  text-align: center;
  font-weight: 600;
  font-size: 3rem;
  width: 100%;
  background-color: rgb(37,39,39); 
}
section{
  min-height: 50vh;
  width: 100%;
  padding: 100px 0;
  display: flex;
  align-items: center;
  justify-content: center;
}
.title{
  width: 100%;
  color: aliceblue;
  position: absolute;
  top: 600px;
  font-size: 3rem;
  font-weight: 700;
  text-align: center;
  background-color: rgb(37,39,39); 
}
.container p{
  font-size: 2rem;
  font-weight: 300;
  line-height: 3rem;
  text-align: justify;
}
.container button{
  margin-top: 40px;
  width: fit-content;
  padding: 2rem;
  font-size: 1.5rem;
  background-color: rgb(25,28,29);
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  align-self:flex-end;
}
.container button:hover{
  background-color: whitesmoke;
  color: blue;
  font-size: 2rem;
  font-weight: 700;
}
  .quiz-container {
    height: 400px;
    align-items: center;
      width: 800px;
      background: #3498db;
      padding: 20px;
      margin-top: 100px;
      margin-left: 500px;
      border-radius: 12px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
    }
    h2 {
      margin-bottom: 20px;
    }
    .btn {
      display: block;
      width: 100%;
      margin: 8px 0;
      padding: 10px;
      background: azure;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      transition: background 0.3s;
    }
    .btn:hover {
      color: white;
      background: black;
    }
    .btn.correct {
      background: #90ee90;
    }
    .btn.wrong {
      background: #ff7f7f;
    }
    #next-btn {
      background: #0d0e0f;
      color: #fff;
      margin-top: 15px;
      display: none;
    }
    #answer-buttons{
      color: #fff;
      font-size: 45px;
      font-style: bold;
    }

     .carousel {
      position: relative;
      align-items: center;
      margin-left: 500px;
      width: 90%;
      max-width: 900px;
      overflow: hidden;
      border-radius: 12px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.2);
    }

    .slides {
      display: flex;
      /* transition: transform 0s ease-in-out; */
    }

    .slides img {
      width: 100%;
      border-radius: 12px;
    }

    /* Navigation buttons */
    .btns {
      position: absolute;
      top: 50%;
      transform: translateY(-50%);
      background: rgba(0, 0, 0, 0.5);
      color: #fff;
      border: none;
      padding: 20px 15px;
      cursor: pointer;
      border-radius: 50%;
    }

    .btns:hover {
      background: rgba(0, 0, 0, 0.8);
    }

    .prev {
      left: 10px;
    }
    .next {
      right: 10px;
    }

    /* Dots for indicators */
    .dots {
      text-align: center;
      position: absolute;
      bottom: 10px;
      width: 100%;
    }
    .dot {
      display: inline-block;
      height: 10px;
      width: 5px;
      margin: 5px 5px;
      background: #bbb;
      border-radius: 50%;
      cursor: pointer;
    }
    .dot.active {
      background: #333;
    }
    #img1{
      text-align: center;
      font-weight: 700;
      background-color: #333;
      color: #bbb;
    }

       @media (375px <= width <= 667px){
      .quiz-container{
        margin: 0;
        height: auto;
        align-content:flex-start;
        width: fit-content;
      }
      #head1{
        width: fit-content;
      }
      .carousel{
        width: fit-content;
        margin-left:30px;
      }
    }
       @media (344px <= width <= 882px){
      .quiz-container{
        margin: 0;
        height: auto;
        align-content:flex-start;
        width: fit-content;
      }
      #head1{
        width: fit-content;
      }
      .carousel{
        width: fit-content;
        margin-left:30px;
      }
    }
    @media(820px < width <= 1180px){
      #head1{
        width: 100%;
      }
      .quiz-container{
        margin: auto;
        background-color: brown;
        width:100%;
        font-size: 3rem;
        font-weight: 800;
        height: 500px;
      }
      .container{
        height: 800px;
      }
      .container button{
        align-self: center;
      }
      .carousel{
        margin-left: 50px;
        align-self: center;
      }
    }
</style>
<body>
    <h1 id="head1">Quiz: Let's Check your Knowledge &#128512;</h1>
 <div class="quiz-container">
    <h2 id="question">Question text</h2>
    <div id="answer-buttons"></div>
    <button id="next-btn" class="btn">Next</button>
  </div>
        
    <br><br>
    <h1 class="title">Joke Generator &#128513;</h1>
    <br><br><br>
    <div class="container">
    <section class="sect">
        <div class="joke">
            <p></p>
        </div>
        <button>Get a new Joke</button>
    </div>
    </section>
    <br><br>
    <h1 id="img1">Image Carousel</h1>
    <br>
     <div class="carousel">
    <div class="slides">
      <img src="flower.jpg" alt="Image 1">
      <img src="flower1.jpg" alt="Image 2">
      <img src="flower2.jpg" alt="Image 3">
      <img src="flower3.jpg" alt="Image 4">
      <img src="flower4.jpg" alt="Image 5">
      <img src="flower5.jpg" alt="Image 6">
      <img src="flower6.jpg" alt="Image 7">
      <img src="flower7.jpg" alt="Image 8">
      <img src="flower8.jpg" alt="Image 9">
      <img src="flower9.jpg" alt="Image 10">
      <img src="game1.png" alt="Image 11">
      <img src="game2.jpg" alt="Image 12">
    </div>
    <button class="btns prev">&#10094;</button>
    <button class="btns next">&#10095;</button>
    <div class="dots"></div>
  </div>
    <script>
        const button=document.querySelector(".container button");
const jokediv=document.querySelector(".container .joke p");

document.addEventListener("DOMContentLoaded",getjoke);
button.addEventListener("click",getjoke);

async function getjoke() {
    const jokedata =await fetch("https://icanhazdadjoke.com/",{
        headers:{
            Accept: "application/json"
        }
    });
    const jokeobj = await jokedata.json();
    jokediv.innerHTML=jokeobj.joke;
    console.log(jokedata);
}
 const questions = [
      {
        question: "Which language is used for web development?",
        answers: [
          { text: "Python", correct: false },
          { text: "HTML", correct: true },
          { text: "C++", correct: false },
          { text: "Java", correct: false }
        ]
      },
      {
        question: "What does CSS stand for?",
        answers: [
          { text: "Cascading Style Sheets", correct: true },
          { text: "Creative Style System", correct: false },
          { text: "Computer Styled Sheets", correct: false },
          { text: "Code Styling Syntax", correct: false }
        ]
      },
      {
        question: "Which tag is used to link JavaScript in HTML?",
        answers: [
          { text: "link", correct: false },
          { text: "script", correct: true },
          { text: "style", correct: false },
          { text: "js", correct: false }
        ]
      },
      {
        question: "Which is not a programming language ?",
        answers: [
          { text: "C", correct: false },
          { text: "Hindi", correct: true },
          { text: "Python", correct: false },
          { text: "Java", correct: false }
        ]
    }
    ];

    const questionElement = document.getElementById("question");
    const answerButtons = document.getElementById("answer-buttons");
    const nextButton = document.getElementById("next-btn");

    let currentQuestionIndex = 0;
    let score = 0;

    function startQuiz() {
      currentQuestionIndex = 0;
      score = 0;
      nextButton.innerHTML = "Next";
      showQuestion();
    }

    function showQuestion() {
      resetState();
      let currentQuestion = questions[currentQuestionIndex];
      questionElement.innerHTML = currentQuestion.question;

      currentQuestion.answers.forEach(answer => {
        const button = document.createElement("button");
        button.innerHTML = answer.text;
        button.classList.add("btn");
        answerButtons.appendChild(button);
        if (answer.correct) {
          button.dataset.correct = answer.correct;
        }
        button.addEventListener("click", selectAnswer);
      });
    }

    function resetState() {
      nextButton.style.display = "none";
      while (answerButtons.firstChild) {
        answerButtons.removeChild(answerButtons.firstChild);
      }
    }

    function selectAnswer(e) {
      const selectedBtn = e.target;
      const isCorrect = selectedBtn.dataset.correct === "true";
      if (isCorrect) {
        selectedBtn.classList.add("correct");
        score++;
      } else {
        selectedBtn.classList.add("wrong");
      }
      Array.from(answerButtons.children).forEach(button => {
        if (button.dataset.correct === "true") {
          button.classList.add("correct");
        }
        button.disabled = true;
      });
      nextButton.style.display = "block";
    }

    function showScore() {
      resetState();
      questionElement.innerHTML = `You scored ${score} out of ${questions.length}! 🎉`;
      nextButton.innerHTML = "Play Again";
      nextButton.style.display = "block";
    }

    function handleNextButton() {
      currentQuestionIndex++;
      if (currentQuestionIndex < questions.length) {
        showQuestion();
      } else {
        showScore();
      }
    }

    nextButton.addEventListener("click", () => {
      if (currentQuestionIndex < questions.length) {
        handleNextButton();
      } else {
        startQuiz();
      }
    });

    startQuiz();


    const slides = document.querySelector(".slides");
    const images = document.querySelectorAll(".slides img");
    const prevBtn = document.querySelector(".prev");
    const nextBtn = document.querySelector(".next");
    const dotsContainer = document.querySelector(".dots");

    let index = 0;

    // Create dots dynamically
    images.forEach((_, i) => {
      const dot = document.createElement("span");
      dot.classList.add("dot");
      if (i === 0) dot.classList.add("active");
      dot.addEventListener("click", () => goToSlide(i));
      dotsContainer.appendChild(dot);
    });
    const dots = document.querySelectorAll(".dot");

    function updateCarousel() {
      slides.style.transform = `translateX(${-index * 100}%)`;
      dots.forEach(dot => dot.classList.remove("active"));
      dots[index].classList.add("active");
    }

    function nextSlide() {
      index = (index + 1) % images.length;
      updateCarousel();
    }

    function prevSlide() {
      index = (index - 1 + images.length) % images.length;
      updateCarousel();
    }

    function goToSlide(i) {
      index = i;
      updateCarousel();
    }

    nextBtn.addEventListener("click", nextSlide);
    prevBtn.addEventListener("click", prevSlide);

    // Auto slide every 4 seconds
    setInterval(nextSlide, 4000);
    </script>
</body>
</html>
