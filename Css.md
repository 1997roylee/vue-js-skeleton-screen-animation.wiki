.card{
  width: 300px;
  height: 300px;
  animation: loading 1s cubic-bezier(0.4, 0, 0.4, 0.99) infinite;
/*   background-color: gray; */
}

@keyframes loading{
  0%{
    background-color: #dfdedf;
  }
  50%{
    background-color: #eaeaea;
  }
  100%{
    background-color: #dfdedf;
  }
}
