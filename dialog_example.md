Welcome to the Bixby wiki!
template-macro-def (id) {
  params {
    param (x) {
      type (Boolean)
    }
    param (y) {
      type (Text)
    }
  }

  content {
    if (x) {
      template ("#{y}")
    } else {
      template ("O que você quer colocar como assunto do e-mail?")
    }
  }
}

![](https://photos.google.com/photo/AF1QipPzUdDqtcrXKcZKzKVKHpPjbIKWufUGPHBqzYil)