Most information for the Node.js bindings can be found in the repository [Readme](https://github.com/nomic-ai/gpt4all/blob/main/gpt4all-bindings/typescript/README.md) of the bindings and the [spec folder](https://github.com/nomic-ai/gpt4all/tree/main/gpt4all-bindings/typescript/spec).

The following is a small code example to get started.

# Chat Completion Example
```js
import { LLModel, createCompletion, DEFAULT_DIRECTORY, DEFAULT_LIBRARIES_DIRECTORY, loadModel } from '../src/gpt4all.js'

const model = await loadModel( 'mistral-7b-openorca.gguf2.Q4_0.gguf', { verbose: true, device: 'gpu' });

const completion1 = await createCompletion(model, 'What is 1 + 1?', { verbose: true, })
console.log(completion1.message)

const completion2 = await createCompletion(model, 'And if we add two?', {  verbose: true  })
console.log(completion2.message)

model.dispose()
```