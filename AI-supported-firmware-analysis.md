Firmware analysis can profit from the latest enhancement of AI technology. 

# EMBA AI integration

As part of the introduction of quest-modules the q02 modules provides a simple way of querying the OpenAI-API with custom questions and code snippeds

## Configuration Step1 - Free

Use the `config/gpt_config.env.template` file to generate the following `config/gpt_config.env` file:
   * `OPENAI_API_KEY="sk-XXXXXXXXXXXXXXXXXXXX"`
   * `GPT_QUESTION="For the following code I need you to tell me how an attacker could exploit it and point out all vulnerabilities:"`
   * `MINIMUM_GPT_PRIO=3`
-> The `OPENAI_API_KEY` variable has to be set to be able to make API calls

To generate a API key go to [OpenAI-API-keys](https://platform.openai.com/account/api-keys)

## Configuration Step2 (optional)- Requires Payment Plan for OpenAI-API

1. `export GPT_OPTION=2` will enable the Module to make unrestricted API-calls
2. changing the template under `config/gpt_template.json`, for example doing: 
  
  `"model": "gpt-4"` 

should enable gpt-4 functionality (only available on payment plan)

## Configuration Step3 - enabling the Q02-module

Either enable it via `export GPT_OPTION=<1/2>`
or use the scan profile under `scan-profiles/default-scan-gpt.emba`
