# Aim:	Comprehensive Report on the Fundamentals of Generative AI and Large Language Models (LLMs)
Experiment:
Develop a comprehensive report for the following exercises:
1.	Explain the foundational concepts of Generative AI. 
2.	Focusing on Generative AI architectures. (like transformers).
3.	Generative AI applications.
4.	Generative AI impact of scaling in LLMs.

# Algorithm: Step 1: Define Scope and Objectives
1.1 Identify the goal of the report (e.g., educational, research, tech overview)
1.2 Set the target audience level (e.g., students, professionals)
1.3 Draft a list of core topics to cover
Step 2: Create Report Skeleton/Structure
2.1 Title Page
2.2 Abstract or Executive Summary
2.3 Table of Contents
2.4 Introduction
2.5 Main Body Sections:
•	Introduction to AI and Machine Learning
•	What is Generative AI?
•	Types of Generative AI Models (e.g., GANs, VAEs, Diffusion Models)
•	Introduction to Large Language Models (LLMs)
•	Architecture of LLMs (e.g., Transformer, GPT, BERT)
•	Training Process and Data Requirements
•	Use Cases and Applications (Chatbots, Content Generation, etc.)
•	Limitations and Ethical Considerations
•	Future Trends
2.6 Conclusion
2.7 References
________________________________________
Step 3: Research and Data Collection
3.1 Gather recent academic papers, blog posts, and official docs (e.g., OpenAI, Google AI)
3.2 Extract definitions, explanations, diagrams, and examples
3.3 Cite all sources properly
________________________________________
Step 4: Content Development
4.1 Write each section in clear, simple language
4.2 Include diagrams, figures, and charts where needed
4.3 Highlight important terms and definitions
4.4 Use examples and real-world analogies for better understanding
________________________________________
Step 5: Visual and Technical Enhancement
5.1 Add tables, comparison charts (e.g., GPT-3 vs GPT-4)
5.2 Use tools like Canva, PowerPoint, or LaTeX for formatting
5.3 Add code snippets or pseudocode for LLM working (optional)
________________________________________
Step 6: Review and Edit
6.1 Proofread for grammar, spelling, and clarity
6.2 Ensure logical flow and consistency
6.3 Validate technical accuracy
6.4 Peer-review or use tools like Grammarly or ChatGPT for suggestions
________________________________________
Step 7: Finalize and Export
7.1 Format the report professionally
7.2 Export as PDF or desired format
7.3 Prepare a brief presentation if required (optional)



# Output
Generative AI Explained: A Second
Perspective

The Prompt
This document was generated from a second, differently framed prompt, so that its
explanations take a fresh route through the same five topics.
Act as a university lecturer who is also a working machine learning engineer. Produce a
professional study document of ten to twenty-five pages on Generative AI, written only
as plain paragraphs under simple headings, with no tables, borders, colours or decorative
formatting. Prefer explanation through intuition, worked reasoning and concrete
scenarios instead of definitions alone, and keep every claim technically accurate and
appropriately hedged where figures are uncertain. Cover five topics in order. One: the
foundational concepts of Generative AI, explained through the ideas of learning a
distribution, compression, prediction and creativity, including how generative systems are
trained and how their outputs are controlled. Two: Generative AI architectures, with a
step-by-step walk-through of how a transformer processes a sentence from raw text to a
predicted next word, and how it compares with alternatives. Three: the applications of
these architectures, organised by workflow and by the design decisions a team must
make when adopting them. Four: the impact of scaling in large language models, including
the trade-offs, the practical limits and the changing view of what scale can and cannot
achieve. Five: what a large language model is and how it is built, told as the life cycle of an
engineering project from planning to retirement. End with a short conclusion. Avoid
repeating textbook phrasing and avoid inventing sources or statistics.
1. Foundations of Generative AI
1.1 Starting from a Simple Question
A useful way to understand generative AI is to begin with a simple question: what does it
mean for a machine to produce something new? A calculator produces new numbers, but
it does so by following exact rules written by a programmer. A generative model produces
new text, pictures or sounds without anyone writing rules for how a sentence should be
formed or how a face should look. Instead, it is shown an enormous number of examples
and discovers, through a process of repeated adjustment, what makes the examples what
they are. After training, it can create new items that follow the same patterns. The
foundational concepts of the field are therefore about learning from examples,
representing what has been learned, and turning that learning back into new output.
1.2 Learning a Distribution
Imagine every possible sentence of ten words. The overwhelming majority are
meaningless strings of words, and only a tiny fraction are sensible English. The set of
sensible sentences, weighted by how likely each one is to occur, forms a probability
distribution over the space of all possible sentences. The same is true of images: among
all possible arrangements of pixels, almost all look like static, and only a minuscule portion
resemble photographs of the real world. A generative model is an attempt to capture
where in this vast space the realistic examples lie, and how likely each region is.
Training pushes the model to assign high probability to examples that resemble the
training data and low probability to everything else. Once it has done so, generating a new
example is a matter of sampling from the places where probability is high. This explains
why generative models can produce outputs that never appeared in their training data
yet still look natural: the model has learned the shape of the region of realistic examples,
not a list of stored examples.
It also explains a central weakness. The model knows what is likely, not what is true. If a
false statement is phrased in a style that is common in the training data, the model may
find it just as natural as a true one. Recognising this difference between plausibility and
truth is essential to using the technology wisely.
1.3 Prediction as the Engine of Learning
The most successful training recipe for text is surprisingly modest: hide the next word
and ask the model to guess it. Consider the sentence the capital of France is. To predict
the next word well, a model benefits from knowing geography. Consider a sentence that
begins with a sum such as twelve plus thirty equals. To predict well, the model benefits
from learning arithmetic. Consider a half-written piece of computer code. To predict the
next line, the model benefits from understanding programming logic. In this way, a simple
task, repeated across trillions of examples, creates pressure to acquire a wide range of
knowledge and skills, because each skill helps reduce the prediction error somewhere in
the data.
This is called self-supervised learning because the answers come from the data itself and
require no human to label them. Its great advantage is scale: any large body of text, code,
images or audio can serve as training material. Its great limitation is that the model is
trained to imitate the data, including its errors, prejudices and gaps, and not to pursue
truth or usefulness directly. Later stages of training are therefore needed to refine
behaviour.
1.4 Compression and Understanding
A second way to view generative models is as compressors. A model with billions of
parameters is trained on data far larger than itself, so it cannot memorise everything. It
must instead discover regularities that allow many examples to be described with fewer
numbers. Learning that English sentences have subjects and verbs, that dogs resemble
each other in certain ways, or that sunlight casts shadows in a consistent direction is a
form of compression, because it replaces many individual facts with a single general rule.
There is a long-standing idea in information theory that good prediction and good
compression are two sides of the same coin: a system that can predict data well can
encode it in fewer bits. Seen this way, the capabilities of a language model are a byproduct of an effort to compress text efficiently. Whether this deserves to be called
understanding is a matter of philosophical debate, but it is clear that the internal
representations the model forms are useful for many purposes beyond the task on which
it was trained.
1.5 Representations, Features and Latent Variables
Inside a trained network, every input is represented as a pattern of numbers. These
patterns are not designed by hand. They emerge during training, and they tend to
organise themselves so that meaningful similarities correspond to geometric closeness. In
a vision model, early layers respond to edges and colours, middle layers to textures and
parts, and later layers to whole objects. In a language model, early layers capture word
forms and local grammar, while later layers capture meaning, intent and context.
The term latent variable refers to an underlying factor that is not observed directly but
explains the data, such as the pose of a face, the sentiment of a sentence, or the artistic
style of a painting. Some generative models deliberately learn a compact latent space of
such factors, so that new outputs can be created by choosing values in that space. This is
how an image generator can interpolate between two faces, or how a user can adjust the
mood of a generated paragraph.
1.6 How Training Actually Works
A neural network begins with randomly set parameters, so its first predictions are poor.
For each batch of training examples, the model makes predictions, a loss function
measures the gap between predictions and reality, and an algorithm called
backpropagation calculates how much each parameter contributed to the error. An
optimiser then nudges every parameter slightly in the direction that would have reduced
the error. Repeating this process billions of times gradually moves the network from
random behaviour to useful behaviour.
Several practical issues shape this process. If a model fits the training data too closely, it
may memorise instead of generalising, a problem called overfitting, which is controlled by
using diverse data, regularisation techniques and held-out validation sets. If the learning
rate is too high, training can become unstable. If the data are unrepresentative, the
resulting model will be biased in the same way. Good training is therefore as much about
careful data and monitoring as about the algorithm.
1.7 Four Ways of Generating
Generative systems differ in how they turn learned knowledge into output.
Autoregressive models build a sequence one piece at a time, each choice depending on
what came before, much as a person writes a sentence word by word. Latent-variable
models, such as variational autoencoders, decode a compact code into a full example.
Adversarial models train a generator by having it compete against a critic that tries to
detect fakes. Diffusion models begin with random noise and refine it through many small
steps toward a coherent sample, somewhat like a sculptor gradually revealing a figure
within a block of stone. These approaches make different trade-offs among quality,
diversity, speed and ease of training, and no single one is best for every medium.
1.8 Randomness, Creativity and Control
Two requests with identical prompts can produce different answers because generation
involves controlled randomness. A temperature setting adjusts how adventurous the
choices are. At low temperature, the model nearly always picks the most probable
continuation and gives consistent, conservative answers, which suits factual or technical
tasks. At high temperature, less likely options are chosen more often, giving more varied
and surprising results, which suits brainstorming or fiction. Other controls limit the choice
to the most probable group of candidates, penalise repetition, or set a maximum length.
Whether this randomness amounts to creativity is debated. The model recombines
patterns learned from human work, and it does not have personal experiences or
intentions. Yet the recombination can yield genuinely useful novelty, and many human
creative processes also involve recombining existing ideas. In practice, generative AI
works best as a collaborator that provides drafts and options, with a human supplying
direction and judgement.
1.9 From Raw Model to Assistant
A model trained only to predict the next token is a base model. To make it follow
instructions, developers apply further training on examples of good question-and-answer
behaviour and on human preferences about which answers are better. This changes the
model from a text continuer into an assistant. Users then interact through prompts, and
the model can learn what is wanted from instructions or from a few examples placed in
the prompt, an ability known as in-context learning. It is a remarkable property, because
the model changes its behaviour without any change to its parameters.
1.10 Known Weaknesses
The weaknesses follow directly from the foundations. Because the model optimises
plausibility, it can hallucinate. Because it learns from human text, it inherits biases.
Because its knowledge is frozen at the end of training, it cannot know recent events
without external tools. Because its internal workings are distributed across billions of
parameters, its decisions are hard to explain. And because it can be steered by text, it can
be manipulated by cleverly crafted inputs. Responsible use means verifying important
outputs, grounding the model in reliable sources and keeping humans accountable for
decisions.
1.11 Summary
Generative AI learns the distribution of data by predicting and compressing it, forms
internal representations that capture meaningful structure, and produces new content by
sampling with adjustable randomness. Its power and its weaknesses both arise from the
same fact: it is optimised to produce what is likely, and not what is verified.
<img width="585" height="552" alt="Screenshot 2026-12-02 134641" src="https://github.com/user-attachments/assets/fbac79c0-addb-4c50-9901-1842cb85cd1e" />
1. Foundations of Generative Al
A calm lake
at sunrise...
Training examples Learn the distribution
(compression & prediction) New, original
outputs
Generative Al learns from many examples, finds the patterns
in the data (the distribution), compresses what it has learned,
and uses prediction to create new, original outputs. The model
learns how the data is structured and then generates new
content that follows the same patterns, with the output
controlled through prompts and settings.
2. Generative AI Architectures: A Walk-Through of the
Transformer
2.1 The Problem Architectures Must Solve
Every generative architecture must answer three practical questions. How does it
represent the input so that a computer can work with it? How does it let different parts of
the input influence one another, so that the meaning of a word can depend on the words
around it? And how does it turn its internal state into an output, one step at a time or all at
once? Different architectures answer these questions differently, and the transformer's
answers happened to fit modern hardware and large datasets exceptionally well. The
clearest way to understand it is to follow a single sentence through the network.
2.2 The Older Approaches in Brief
Before transformers, the standard answer to the second question was recurrence. A
recurrent network reads a sentence from left to right, updating a summary of everything
seen so far after each word. The difficulty is that the summary has fixed size, so details
from early words are gradually overwritten, and the network cannot read words in parallel
because each step needs the result of the previous one. Convolutional networks
answered the question differently, by looking at small neighbourhoods of the input and
combining them in layers, which works well for images but needs many layers before
distant parts can interact. Both designs were successful in their time, and their limits
motivated the search for something that allowed direct, parallel interaction between all
parts of the input.
2.3 Step One: Splitting Text into Tokens
Suppose the input is the sentence the bank raised interest rates. The tokenizer divides it
into pieces from a fixed vocabulary. Common words usually become single tokens,
whereas rare or long words may be broken into several pieces. Each piece is replaced by a
number. The model never sees letters or words as such, only a sequence of numbers. This
is why models sometimes struggle with tasks that depend on individual letters, such as
counting the characters in a word: the information is hidden inside tokens that the model
treats as units.
2.4 Step Two: Turning Tokens into Vectors
Each number is looked up in a table that returns a vector, a list of perhaps several
thousand decimal values. These vectors begin as arbitrary and are refined during training
until they carry meaning. At this stage, the vector for the word bank is the same whether
the sentence concerns a river or a financial institution, because the model has not yet
looked at the surrounding context. The remaining layers exist to fix exactly that.
2.5 Step Three: Marking Position
Because the layers process all tokens at once, the model must be told the order of the
words. Position information is blended into the vectors so that the model can tell which
word came first and how far apart two words are. Modern models often use a method that
rotates the vectors by an angle proportional to position, which makes the attention
calculation naturally sensitive to relative distance. Without any positional signal, the
model would treat a sentence as a bag of words.
2.6 Step Four: Attention as Selective Reading
Attention is best understood as a lookup system in which every word asks a question and
every word offers an answer. For each token, the network produces a query that
describes what it needs, a key that describes what it can offer, and a value that carries its
content. The model compares each token's query with every key. A high match means
that token's value is important to the asking token, and the matches are converted into
weights that add up to one. The asking token then collects a blend of values weighted by
importance.
Applied to the example sentence, the word bank asks about its context and finds strong
matches with interest and rates. Its vector is then updated with information from those
words, moving it toward the financial meaning. In a different sentence, strong matches
with river and water would move it elsewhere. This is how one layer begins to resolve
ambiguity, and stacking many layers allows increasingly subtle relationships to be built up,
such as who a pronoun refers to or which verb a distant adverb modifies.
In a text generator, tokens are only allowed to look at earlier tokens. This restriction is
called causal masking, and it enforces the rule that each position predicts the future
using only the past. In a model designed for understanding rather than generation, tokens
may look in both directions.
2.7 Step Five: Many Heads, Many Perspectives
A single attention calculation yields a single pattern of focus, but language has many
kinds of relationships at once. Multi-head attention runs several attention calculations
side by side, each with its own learned queries, keys and values. Analyses of trained
models show that heads often specialise: some track grammatical agreement, some link
pronouns to their referents, some attend to the previous token, and some appear to copy
information from earlier in the text. The results are combined, giving each token a richer
updated representation.
2.8 Step Six: The Feed-Forward Layer and Stability Tools
After attention gathers information from other positions, a feed-forward layer processes
each token on its own, transforming the gathered information through a wide
intermediate space. A helpful analogy is that attention is a meeting where people
exchange information, and the feed-forward layer is the time each person spends
individually thinking about what they heard. Much of the model's stored knowledge is
thought to reside in these layers. Residual connections let each layer add its contribution
to the existing representation instead of replacing it, which keeps information and
gradients flowing through dozens of layers. Normalisation keeps the numbers in a
manageable range so that training remains stable.
2.9 Step Seven: Repeating and Predicting
The attention and feed-forward steps together form one block, and a model repeats this
block many times, from a dozen in small models to over a hundred in the largest. After the
final block, the representation at the last position is converted into a score for every
token in the vocabulary, and those scores become probabilities. If the sentence so far is
the bank raised interest, the model might assign high probability to rates and much lower
probability to unrelated words. A token is chosen, added to the sequence, and the entire
process runs again to produce the next one. To avoid repeating work, the model keeps the
keys and values of earlier tokens in memory, which is why long conversations consume
more memory.
2.10 Three Arrangements of the Transformer
The same building blocks are arranged in three main ways. In encoder-only designs, every
token sees every other token, producing representations well suited to classification,
search and measuring similarity between texts. In decoder-only designs, tokens see only
the past, which makes the model a natural generator, and this arrangement now
dominates general-purpose language models. In encoder-decoder designs, an encoder
first reads the whole input, then a decoder generates the output while consulting the
encoder's representation, which suits translation and summarisation. Many practitioners
find that decoder-only models, given enough scale and training, perform nearly all of
these tasks well enough that the specialised arrangements are used less often.
2.11 Architectures for Images, Audio and Video
Image and video generation usually relies on diffusion. The system starts with random
noise and applies a trained network repeatedly, each time removing a little noise, guided
by a text description encoded as vectors. To make this affordable, the work is done in a
compressed latent space created by an autoencoder, and the result is decoded back to
full resolution at the end. The denoising network was historically a convolutional design
called a U-Net, but transformer-based denoisers, which treat patches of the image or
frames of video as tokens, have become common because they scale in the same
favourable way as language models. Audio systems follow a similar pattern, either by
predicting discrete audio tokens autoregressively or by diffusing in a compressed audio
space.
2.12 Efficiency-Oriented Variations
Several modifications address the main costs of the standard design. Attention becomes
expensive for long inputs because every token is compared with every other, so methods
such as sliding windows, grouped-query attention and optimised memory-aware
implementations reduce that cost. Mixture-of-experts layers allow a model to hold many
specialised sub-networks while activating only a few per token. State-space models
process sequences with a recurrent-style update that has constant memory, and hybrids
combine them with attention. These variations show that the transformer is not a fixed
recipe but a flexible framework that continues to evolve.
2.13 Choosing among Architectures
A practical rule of thumb helps. If the task is generating or reasoning over text or code, a
decoder-only transformer is the default. If the task is retrieving or comparing documents,
an encoder that produces embeddings is more economical. If the task is generating
images, audio or video, a latent diffusion model is the standard choice. If the task involves
several media, a multimodal model combining these components is appropriate. The
choice is increasingly less about the principle of the architecture and more about the
budget for training, the speed required at inference and the quality that users will accept.
2. Generative Al Architectures
The
cat
Transformer
Layers
sits
the
mat
on Token
Embedding
Self-Attention Output
Layer floor
the Feed Forward ?
mat
Next word
prediction Input text
A transformer converts text into numbers, looks at the
whole sentence using self-attention, processes the information
through multiple layers, and predicts the next word. Compared
to earlier models, transformers are more effective at handling
longer context and complex patterns.
2.14 Summary
Following one sentence through a transformer shows its logic: tokens become vectors,
position is added, attention lets words borrow meaning from relevant neighbours, feedforward layers process what was gathered, and repeated blocks refine the representation until the model can predict the next token. Diffusion and its variants play the
corresponding role for images and sound, and a growing family of efficient variations
adapts these ideas to cost and speed constraints.
<img width="580" height="541" alt="Screenshot 2026-12-02 134738" src="https://github.com/user-attachments/assets/22f6b62d-0868-456c-84c9-ded41c0b57c1" />
3. Applications of Generative AI Architectures
3.1 A Workflow View of Applications
Applications of generative AI are often listed by medium, such as text, images and audio.
A more practical view is by workflow, because organisations adopt the technology to
change how work gets done, not to admire a model. Across industries, most uses fall into a
few recurring patterns: drafting and rewriting, summarising and extracting, searching and
answering, creating media, assisting with code, analysing and designing in science and
engineering, and acting through tools. For each pattern, a particular architecture does the
heavy lifting, and understanding that link helps teams choose sensibly.
3.2 Drafting and Rewriting
The simplest and most common pattern is producing a first version of something and then
improving it. A decoder-only language model can draft a report from bullet points, convert
technical findings into a plain-language summary, adjust a message for a different
audience, correct grammar, or produce several variations of a headline. The value lies in
speed and in overcoming the blank page. A person reviews and edits the result, so quality
is controlled by human judgement. Typical risks are bland or generic phrasing, small
factual errors that slip past a tired reviewer, and the temptation to send text without
reading it. Teams manage these by defining what must always be checked, such as names,
figures and commitments.
3.3 Summarising and Extracting
Language models read long material quickly. They can condense a hundred-page contract
into the main obligations, produce minutes from a transcript, pull invoice numbers and
dates from scanned documents, and classify support tickets by topic and urgency.
Extraction tasks are especially attractive because the output can be validated against a
schema, for example by checking that a date field really contains a date. Long documents
strain the model's context window, so engineers split them into sections, summarise each,
and combine the results. The main danger is omission: a summary may leave out a critical
clause without warning, so high-stakes use requires sampling and review.
3.4 Searching and Answering
Organisations hold large amounts of knowledge in documents that nobody can find.
Retrieval-augmented systems combine an embedding model, which turns documents and
questions into vectors so that similar meanings can be matched, with a language model,
which writes an answer from the retrieved passages. This pattern powers internal help
desks, policy assistants, technical support tools and research aides. Success depends
less on the language model than on the quality of the document collection, the way
documents are split into passages, the freshness of the index and the access controls
that ensure people only see what they are allowed to see. A good system shows the
source passages so users can verify claims.
3.5 Creating Media
In creative and marketing work, diffusion-based and transformer-based generators
produce images, illustrations, product visuals, short videos, voice-overs and music.
Designers use them early in a project to explore directions quickly, and later to produce
variations, resize assets or edit parts of an image. Film and game teams use them for
concept art and previsualisation. Practical issues include maintaining a consistent brand
style across outputs, which is addressed by fine-tuning or by supplying reference images,
and handling legal questions about training data and ownership. Many organisations
adopt policies requiring disclosure when content is synthetic and use provenance
metadata to indicate its origin.
3.6 Assisting with Code
Code assistants use language models trained on programming languages. They suggest
the next lines while a developer types, generate functions from comments, explain legacy
code, write tests, convert code between languages, and help diagnose error messages.
More advanced agents can read a project, plan a change, edit several files and run the test
suite to check their work. The gain is greatest on well-understood, repetitive tasks, and
smaller on novel design problems. Teams adopting these tools typically need practices
such as mandatory code review, automated testing and security scanning, because
generated code can look convincing while containing flaws.
3.7 Science, Engineering and Design
Generative models are increasingly used to propose candidates in design problems
where the search space is huge. In drug discovery, models suggest molecules that fit a
target and predict how proteins fold. In materials research, they propose compounds with
desired properties for batteries or catalysts. In engineering, they generate component
shapes that meet weight and strength requirements. The generated candidates are not
accepted as they are. They are filtered by simulation and then tested in laboratories, so
that generative AI shortens the list of ideas worth testing rather than replacing
experiments. This division of labour, with a model proposing and experiments disposing, is
a good template for other fields.
3.8 Healthcare, Education and Public Services
In healthcare, ambient documentation tools transcribe a consultation and draft a clinical
note for the clinician to approve, which reduces time spent on paperwork. Language
models help patients understand test results and help staff navigate guidelines. In
education, tutoring assistants adapt explanations to a learner, generate practice
questions and give feedback. In public services, they help citizens find and understand
information, translate documents and draft responses to enquiries. In all of these fields,
the stakes for accuracy, fairness and privacy are high, so systems are deployed with
human review, restricted data access, evaluation against representative cases and clear
communication to users about what the tool can and cannot do.
3.9 Acting through Tools: Agents
When a language model is allowed to call tools such as search engines, databases,
spreadsheets, calendars or payment systems, it can carry out tasks rather than merely
describe them. A travel assistant might compare options, check a calendar and prepare a
booking for approval. An analyst assistant might query a database, run calculations and
draft a summary. This pattern is powerful because it connects language ability to real
systems, but it raises the consequences of mistakes. Sensible designs give the agent
narrow permissions, require human approval for irreversible actions such as spending
money or deleting data, keep detailed logs, and protect against prompt injection, in which
instructions hidden in a web page or document attempt to hijack the agent.
3.10 Design Decisions for Adopting Generative AI
Teams adopting these applications face a recurring set of decisions. The first is build
versus buy: whether to use a commercial model through an interface, adapt an openweight model on their own infrastructure, or train their own. Using an existing model is
almost always the right starting point, and training from scratch is rarely justified outside
specialised cases. The second is how to supply knowledge, choosing among prompting,
retrieval and fine-tuning according to whether the knowledge changes often and whether
the behaviour is stable. The third is model size: a smaller and cheaper model may suffice
for classification or formatting, while demanding reasoning calls for a larger one, and many
systems route each request to the cheapest model that can do the job. The fourth is how
to measure success, using a test set built from real examples and metrics that reflect
business value. The fifth is governance: who is accountable, how incidents are handled,
and how data protection and regulation are respected.
3.11 Common Failure Patterns
Experience shows recurring ways that projects go wrong. Teams launch a demonstration
that works on a few examples and then discover that real inputs are messier. They
underestimate the effort of preparing data and integrating with existing systems. They
neglect to measure quality, so that regressions go unnoticed after model updates. They
give users no way to give feedback or correct errors. They ignore the cost of inference at
scale. And they overlook change management, because tools that employees do not trust
or understand will not be used. Addressing these issues is as important to success as
selecting the right model.
3.12 Societal Considerations
Beyond individual projects, wider issues arise. Automation of drafting, translation and
routine analysis will change the content of many jobs, with some tasks disappearing and
others growing in importance. Questions of authorship, compensation and consent for
creative and written works used in training are being contested in courts and legislatures.
Synthetic media makes it easier to deceive, so societies are developing norms and
technical standards for authenticity. And access matters: if only large organisations can
afford the best tools, existing inequalities may widen, which is one reason open models
and efficient small models are valued.
3. Applications and Design Decisions
Chatbots &
Virtual Assistants
</>
Content
Creation
Generative Al
Applications
Image & Video
Generation
Code Generation
Design & Research
Support
Automation
& Productivity
Generative Al can be used in many ways, from chatbots to
creating images and code. When adopting it, a team must
choose the right model, plan the workflow, handle data and
compute needs, set safety rules, and decide how to evaluate
and improve the system.
3.13 Summary
The practical value of generative AI appears in a handful of recurring workflows, each
supported by a suitable architecture: decoder-only transformers for drafting,
summarising, coding and agents; embedding models and retrieval for knowledge access;
and diffusion models for media. Success depends on matching the pattern to the task,
keeping people accountable for outcomes and treating evaluation, data quality and
governance as part of the product.
<img width="585" height="568" alt="Screenshot 2026-12-02 134824" src="https://github.com/user-attachments/assets/619a019f-00d8-4c2e-b679-6b5a0710dd5e" />
4. The Impact of Scaling in Large Language Models
4.1 The Scaling Bet
In the late 2010s, a small number of research groups made a bet that turned out to shape
the field: that making language models much larger, and training them on much more text
with much more computation, would keep producing better models, and that the
improvement would be steady enough to plan around. The bet paid off, and the term
scaling now refers to the strategy of growing three quantities together: the number of
parameters in the network, the number of tokens it learns from, and the amount of
computation spent in training. Understanding scaling means understanding why the bet
worked, what it cost, where it stops working, and what has been learned about using
resources wisely.
4.2 What the Scaling Laws Say
Empirical studies found that the error a language model makes on unseen text falls along
a smooth curve as any of the three quantities grows, provided the others are not a
bottleneck. On a chart with logarithmic axes the relationship appears as a nearly straight
line, which is the signature of a power law. The practical meaning is that a tenfold increase
in compute reliably buys a fixed proportional reduction in error, and that one can estimate
how well a very large model will perform by training several small ones and extrapolating.
This predictability matters enormously for an organisation about to spend a large budget
on a single training run, because it reduces the risk of an unpleasant surprise.
Two features of the curves deserve emphasis. First, the improvement never reaches a
sudden wall within the range studied, which encouraged ever larger efforts. Second, the
curves describe average error on text prediction, which is related to, but not the same as,
usefulness on a particular task. A model with lower prediction error is generally better at
many tasks, but the correspondence is not exact.
4.3 Balancing Model Size and Data
The early scaling studies suggested that models should be made very large and trained on
relatively little data. Later work showed that this allocation was wasteful and that, for a
fixed budget, parameters and training tokens should grow together, at roughly twenty
tokens per parameter. A smaller model trained on much more data could match or exceed
a far bigger model that had seen less. Researchers described the earlier giant models as
undertrained.
The story did not end there, because the best allocation depends on what the model will
be used for. Training is a one-time cost, but serving a model to millions of people is a
recurring cost that grows with usage and with model size. If the model will be heavily
used, a team may rationally train a smaller model on far more data than the balanced ratio
suggests, accepting a higher training bill in exchange for a cheaper model to run for years.
This is why many widely used models today are comparatively compact yet trained on an
enormous number of tokens.
4.4 What Scale Buys: Capability
Increases in scale have been associated with improvements in many dimensions. Larger
models absorb more factual knowledge, follow longer and more complicated instructions,
handle more languages, write more coherent long passages and make fewer simple errors.
They learn new tasks from fewer examples in the prompt. Perhaps most important, they
provide a better foundation for later training: a stronger base model responds more
effectively to fine-tuning and preference training, so the benefits of scale are partly
realised in the quality of the finished assistant.
The literature also describes emergent abilities, meaning skills that seem to appear only
after a model passes a certain size, such as solving multi-step word problems by writing
out reasoning. Whether these represent true thresholds is disputed. Some researchers
have shown that when performance is measured in a more graded way, the apparent jump
becomes a smooth rise, which suggests that the threshold is partly an artefact of how
success is scored. A balanced reading is that capability improves continuously, while the
usefulness of a capability can seem to switch on once it becomes reliable enough.
4.5 What Scale Costs
The costs rise steeply. Training a leading model requires thousands of specialised chips
running in coordination for weeks or months, with expenses reported in the tens of
millions of dollars or more, though precise numbers are seldom published. Because
performance follows a power law, every further reduction in error demands a
multiplicative increase in resources, and so each additional step is more expensive than
the last. Serving the model adds an ongoing cost in hardware, electricity and engineering,
and longer context windows and reasoning-heavy answers raise the cost per request
further.
There are also hidden costs in complexity. Very large training runs are fragile, requiring
teams to manage hardware faults, numerical instability and data pipeline errors. Larger
models are harder to evaluate thoroughly, harder to interpret, and slower to iterate on,
since each experiment takes longer and costs more. These practical frictions are part of
why progress is not purely a function of money.
4.6 Where Scaling Runs into Limits
Several limits are visible. The supply of high-quality human-written text is finite, and the
largest training sets are approaching a substantial share of what is publicly available,
which pushes developers toward licensed, multilingual, multimodal and synthetic data.
Synthetic data can help, particularly in mathematics and programming where answers can
be checked, but unfiltered model-generated text can narrow the diversity of a model's
output if used carelessly.
Another limit is that some problems do not yield to size alone. Models still produce
confident falsehoods, can be inconsistent on long chains of reasoning, and can be misled
by adversarial phrasing. Making a model bigger tends to reduce such failures but does not
remove them, which is why techniques such as retrieval, tool use, verification and
targeted training matter alongside scale. A further limit is energy and infrastructure:
building data centres, securing chips and supplying power take years, and these
constraints cap how quickly capacity can grow.
4.7 Beyond Bigger Pre-Training
The field has responded by finding new places to apply scale. One is post-training, where
larger and cleaner sets of examples and preference data make a model more helpful and
safer. Another is reinforcement learning on problems with checkable answers, which
teaches models to reason step by step and to verify their own work. A third is test-time
computation: instead of answering immediately, a model can generate a long chain of
reasoning, try several approaches and choose the best, using extra compute at the
moment of use rather than during training. This changes the economics, because difficult
questions can receive more effort than easy ones, and a modest model that thinks longer
can sometimes match a larger one that answers at once.
4.8 Making Scale Cheaper
A parallel line of research aims to deliver the benefits of scale at lower cost. Mixture-ofexperts designs activate only a part of the network for each token. Quantisation stores
numbers with fewer bits. Distillation trains a small model to imitate a large one,
transferring much of its skill. Better data selection lets a model reach the same quality
with fewer tokens. Hardware improvements and efficient software kernels raise
throughput per chip. Over successive years, the cost of reaching a given level of
capability has fallen substantially, which means that what required a frontier model not
long ago can often be done by a much smaller and cheaper model today.
4.9 Consequences for Society and Industry
Scale has consequences beyond engineering. It concentrates the ability to train frontier
models in a few organisations with access to capital and chips, raising concerns about
competition and about dependence on a handful of providers. It increases energy
demand, and the environmental effect depends on how electricity is generated and how
efficiently models are served. It raises the stakes of safety, because more capable models
can be misused in more powerful ways, which is why developers run structured risk
evaluations and why governments are developing oversight for the most capable systems.
At the same time, the falling cost of capability and the availability of open models extend
access to organisations and individuals who could never train a large model themselves.
4.10 How to Think About Scale
A mature view avoids both hype and dismissal. Scale is a reliable lever, and it explains
much of the progress of recent years. It is not the only lever, and its returns are
diminishing in cost terms. The most effective strategies combine scale with better data,
smarter training methods, extra computation at inference, retrieval and tools, and careful
evaluation. For a user or a company, the sensible question is not how large the model is,
but whether it is good enough, fast enough and affordable for the task, and whether its
failures can be managed.
4.11 Summary
Scaling parameters, data and compute produces smooth and predictable gains, which has
made it the dominant strategy for improving language models. Its costs, its dependence
on data supply, its diminishing returns and its social consequences are equally real, and
the frontier is moving toward combining scale with smarter training, longer reasoning at
inference and greater efficiency.
<img width="585" height="372" alt="Screenshot 2026-12-02 134912" src="https://github.com/user-attachments/assets/6f02d8b5-96e6-4ca9-92ba-381c641ad1bc" />
4. Impact of Scaling in Large Language Models Performance
.
.
Trade-offs
Better performance
Higher cost
More compute & energy
Increased complexity
More risk (bias, misuse)
Model size / Data / Compute
Practical limits
Diminishing returns,
compute and data limits,
training time.
Changing view
Scale helps, but it's not a
magic solution. It improves
capabilities, but doesn't remove
all limitations.
Scaling makes models more capable, but it also brings higher
costs, energy use and new risks. There are real limits, and bigger
is not always better.
5. What a Large Language Model Is and How It Is Built
5.1 A Plain Definition
A large language model is a very large mathematical function, implemented as a neural
network, that takes a sequence of tokens and returns a probability for each possible next
token. Everything it does, from answering questions to writing programs, is built from
repeating that single operation. The word large describes the count of adjustable
numbers inside it, called parameters, which can run from a few billion in compact models
to hundreds of billions or more in the biggest, and also the quantity of text from which
those numbers were set. The model contains no database of facts and no hand-written
rules of grammar. Whatever it knows is encoded in the values of its parameters, which
were shaped by exposure to data.
It helps to keep two things distinct. The model itself is a file of numbers plus a description
of the network that uses them. The product that people talk to is a larger system built
around the model, including instructions that set its behaviour, filters, tools, memory and
an interface. Much of what users experience as the personality or reliability of an
assistant comes from this surrounding system as well as from the model.
5.2 Building an LLM as an Engineering Project
Building a model is best understood as a project with phases, each of which has goals,
risks and deliverables. The phases are planning, data, tokenizer and architecture, pretraining, post-training, evaluation, release, operation and eventual retirement. Mistakes in
early phases are expensive to repair later, because the most costly step, pre-training, is
difficult to repeat.
5.3 Phase One: Planning
The project begins by deciding what the model is for and what resources are available. A
team that wants a general-purpose assistant for many languages makes different choices
from a team that wants a compact model for answering questions about a particular
domain on a phone. The team fixes a compute budget, a target size, a target context
length, the languages and skills to emphasise, the safety requirements and the timeline. It
then runs small experiments, training many tiny models, to fit scaling curves and estimate
how the final model will perform. These experiments are inexpensive compared with the
main run and are used to settle choices about model shape and the proportions of
different kinds of data.
5.4 Phase Two: Data
Data is the raw material, and teams typically spend a large share of their effort on it.
Sources include filtered web pages, books, scientific articles, reference works, code
repositories and, increasingly, licensed collections and synthetic examples. Raw
collections contain duplicated pages, advertisements, broken text, spam, personal
information and unsafe content, so the pipeline applies extraction, language
identification, quality scoring, deduplication, removal of private and harmful material, and
removal of benchmark test questions. The team then decides the mixture, for instance
how much code, mathematics and multilingual text to include, and the order in which data
are presented, since many teams finish training with the highest-quality material.
Documentation of where data came from, and of the rights attached to it, is both good
practice and increasingly a legal expectation.
5.5 Phase Three: Tokenizer and Architecture
The tokenizer is trained on a sample of the data to learn a vocabulary of frequently
occurring character sequences. It must handle any input, including unusual symbols and
different scripts, so it includes fallbacks to bytes. Its design affects cost and fairness,
because text in languages that the tokenizer represents poorly is split into more tokens
and therefore costs more to process.
The architecture is then specified. For most general-purpose models this is a decoderonly transformer, with choices about the number of layers, the width of the
representations, the number of attention heads, the type of position encoding, the
normalisation scheme and whether to use mixture-of-experts layers. These choices are
validated using the small experiments from the planning phase, and conservative, proven
designs are favoured because the main run cannot be repeated easily.
5.6 Phase Four: Pre-Training
Pre-training is where the parameters are learned. The model begins with random values
and is trained to predict the next token across trillions of tokens. The work is divided
across thousands of accelerators using several forms of parallelism: different devices
process different batches of data, split the large matrix operations among themselves, or
hold different layers of the network. A carefully designed learning-rate schedule begins
with a gradual warm-up and then decays, and the optimiser updates all parameters after
each batch.
Operations teams monitor the run continuously. They watch the training loss, check for
sudden spikes that signal instability, run periodic evaluations and save checkpoints so
that work is not lost when hardware fails, which at this scale happens regularly. When
problems arise, engineers may roll back to an earlier checkpoint, adjust settings or
exclude problematic data. In the final stage, the model is often trained on the cleanest
data and its context length may be extended so that it can handle long documents. The
result is a base model with broad knowledge but no instinct for following instructions.
5.7 Phase Five: Post-Training
Post-training turns the base model into an assistant. In supervised fine-tuning, the model
is trained on demonstrations of ideal responses to a wide range of prompts, which
teaches it to follow instructions, use a conversational format and respond in a helpful
style. In preference training, people or carefully guided models compare alternative
responses, and the model is adjusted to produce the preferred kind. This can be done by
training a separate reward model and optimising against it with reinforcement learning, or
by using direct methods that learn from the comparisons themselves. For reasoning,
additional reinforcement learning is applied on problems whose answers can be checked
automatically, which encourages the model to work through steps and verify results.
This phase also shapes the model's boundaries. It teaches the model to decline clearly
harmful requests, to express uncertainty, to avoid revealing private data and to handle
sensitive topics with care. These behaviours must be balanced against helpfulness,
because a model that refuses too readily is frustrating while one that complies with
everything is dangerous. Finding the balance involves repeated rounds of testing and
adjustment.
5.8 Phase Six: Evaluation
Evaluation runs through the whole project, but a formal assessment precedes release.
Automated benchmarks measure knowledge, reasoning, mathematics, programming,
language understanding and long-context ability. Human reviewers compare outputs and
judge quality. Specialist tests examine honesty, bias, toxicity, privacy leakage and
resistance to jailbreak attempts. Red teams, consisting of internal and external experts,
probe the model for dangerous behaviour, and for the most capable models, evaluations
specifically assess potential for serious misuse. Because published benchmarks can
become saturated and can leak into training data, strong teams also build private test sets
and examine real usage after release. The results inform a decision about whether the
model is ready, what safeguards are needed and what limits should be communicated to
users.
5.9 Phase Seven: Release and Serving
To serve a model to many people at once, engineers must make it fast and economical.
They load the model across several accelerators, group incoming requests into batches,
reuse stored attention data for earlier tokens, compress the weights to lower precision,
and sometimes use a small model to draft tokens that a large one verifies. Around the
model, they build the system that makes it a product: a system prompt, retrieval from
document stores, connections to tools, input and output safety filters, usage limits,
monitoring and a way for users to give feedback. Different models are often offered for
different needs, such as a large one for hard problems and a small one for quick,
inexpensive tasks.
5.10 Phase Eight: Operation and Improvement
After release, the team monitors quality, latency, cost and safety incidents. User feedback
and logs, handled with attention to privacy, show where the model fails and what people
actually need. The team may issue updated versions, adjust the surrounding system,
refresh retrieval indexes and respond to newly discovered attacks. Models have a
knowledge cutoff, so they are connected to current information sources when freshness
matters. Documentation describing intended use, known limitations and evaluation
results helps customers use the model appropriately, and clear communication when
behaviour changes prevents surprises for people who depend on it.
5.11 Phase Nine: Retirement
Eventually, newer models replace older ones. Responsible retirement means giving
customers notice, providing a migration path, preserving the ability to reproduce
important results where possible and handling the stored data and weights properly. This
phase is often neglected but is part of a professional life cycle, since many organisations
build products that depend on the particular behaviour of a specific model version.
5.12 Customising an Existing Model
Most organisations never carry out the full project described above. They start from an
existing model and adapt it. Prompting changes behaviour through instructions and
examples. Retrieval supplies current or private knowledge at request time. Fine-tuning
5. Life Cycle of a Large Language Model
4. Evaluation
• Check safety & bias
5. Deployment
• Integrate into products
Monitor in real use
Gather feedback
X
6. Retirement
Handle drift
Remove or replace
Archive data
1. Planning
Define goals
Choose use cases
Plan resources
Clean & filter
Build dataset
2. Data Preparation 3. Training
Collect data Setup infrastructure • Test performance
Train the model
Monitor progress • Fine-tune
Continuous monitoring and improvement
A large language model is built through a cycle, from planning and data preparation to
training, evaluation, deployment and eventual retirement. Each stage needs careful decisions,
ongoing monitoring and iteration to keep the model useful, safe and aligned with real-world needs.
adjusts the model's weights on a specialised dataset, often with parameter-efficient
methods that train only a small added set of parameters, lowering cost and allowing many
variations to share one base. Distillation can create a smaller model for cheaper operation.
Because these methods need far less compute than pre-training, they place the benefits
of large models within reach of much smaller teams.
5.13 Summary
A large language model is a next-token predictor made from a transformer with billions of
learned parameters. It is built through a disciplined sequence of planning, data
preparation, tokenizer and architecture design, large-scale pre-training, post-training for
helpfulness and safety, rigorous evaluation, efficient release, continuous operation and
responsible retirement. Quality at each phase depends on data, engineering care and
honest evaluation, and most organisations obtain their capabilities by adapting existing
models rather than training new ones.
<img width="580" height="287" alt="Screenshot 2026-12-02 134947" src="https://github.com/user-attachments/assets/c87d049d-6b9f-4831-93ac-98fe661ca93c" />
Conclusion
Taken together, the five topics describe a single coherent story. Generative AI rests on the
idea that predicting and compressing data teaches a system the structure of that data.
The transformer gave this idea an architecture that could be trained in parallel and scaled.
Applications grew by matching that capability to recurring workflows, with human
oversight where the stakes are high. Scaling provided predictable gains but also costs and
limits, which are now prompting a shift toward smarter training and inference. And the
construction of a large language model, from data to retirement, is an engineering
discipline in which care and evaluation matter as much as size. Understanding these
connections allows a reader to judge claims about the technology with a clear and
balanced view.


# Result
Thus the experiment was completed by giving same prompt for two different AI tools.
