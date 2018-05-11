## Scaling your tests 
When you have a small amount of tests it's easier to manage, but as your test count starts to grow it might start getting unwieldy to manage. Also, there are probably steps and selectors that you are going to use for multiple tests. Now you could manage those with separate functions that encapsulate the step, but I think the cucumber framework makes the integration more transparent. (You are perfectly fine to disagree with this, and if you are looking for a lighter alternative to this repo check out [gherkin-testcafe](https://github.com/sitegeist/gherkin-testcafe).)

## Business Readable
Another advantage to using Cucumber is it's ability to understood by the non-technical stakeholders. Take the example from our previous exercises. 

```js
test('First test - Form Submission', async function (t) {
    const nameField = Selector('#g2599-name');
    const emailField = Selector('[name="g2599-email"]');
    const submitButton = Selector('input.pushbutton-wide');
    const experienceSelect = Selector('#g2599-experienceinyears');
    const experienceOption = experienceSelect.find('option');
    const commentBox = Selector('#contact-form-comment-g2599-comment');
    const contactFormSubmit = Selector('.contact-form-submission')
    const sentConfirmation = Selector('#contact-form-2599').child('h3')

    await t
        .navigateTo('http://www.globalsqa.com/samplepagetest/')
        .typeText(nameField, 'John Doe')
        .typeText(emailField, 'johndoe@gmail.com')
        .typeText(commentBox, 'This is a comment John Doe')
        .click(experienceSelect)
        .click(experienceOption.withText('5-7'))
        .click(submitButton)
        .expect(contactFormSubmit.child('p').innerText).contains('John Doe')
        .expect(contactFormSubmit.child('p').nth(1).innerText).contains('johndoe@gmail.com')
        .expect(sentConfirmation.innerText).contains('Message Sent')
});
```
Since you're familiar with the TestCafe you can parse through the code and figure out what's going on. If you were to give this test to a non-technical stakeholder would they understand what's going on? Probably not. Cucumber tries to bridge the gap between the technical team and the non-technical team, so everyone understands what work is being done. Let's rewrite the test above in a way that would be seen in a `.feature` file.

```js
Feature: Example Form

  //Process driven example
  Scenario: Form Submission 
  Given I navigate to the example form page
  When I fill out the name field with "John Doe"
  When I fill out the email field with "johndoe@gmail.com"
  When I fill out the comment box with "This is a comment John Doe"
  And I select "5-7" from the experience dropdown
  And I click the "Submit" button
  Then I see "John Doe" in the name field on the submission form 
  Then I see "johndoe@gmail.com" in the email field on the submission form 
  Then I see "This is a comment John Doe" in the message field on the submission form 
  Then I see the "Message Sent" message

  //Business driven example
  Scenario: Form Submission
  Given I navigate to the exmaple form page
  When I fill out the form
  And I submit the form
  Then I see the information I submitted in the submission form
  And I see the "Message Sent" message
```
