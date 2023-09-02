## Summary

Welcome to ClimateWarrior, an innovative, eco-conscious GitHub App that's currently in Alpha stage. ClimateWarrior isn't just a data storage solution. It's part of the global movement towards green software—software designed, developed, used, and disposed of with minimal environmental impact. ClimateWarrior enables you to use GitHub as a free database with automatic versioning and carbon tracking, helping you contribute to the fight against climate change.

Our focus on green software means we're committed to reducing the energy consumption of software, minimizing the resources needed to run software, and promoting reusability and recyclability in software design and development. We also track your Software Carbon Intensity (SCI)—the amount of carbon dioxide equivalent (CO2e) emissions produced per unit of software service provided. This helps you understand your software's environmental impact and provides a benchmark for improvement.

## Features
 
### Eco-Friendly Data Storage

ClimateWarrior transforms GitHub repositories into an eco-friendly database. This approach allows you to leverage the existing infrastructure of GitHub, saving costs and energy. Plus, you get the added advantage of Git's robust version control system, which provides automatic versioning for your data. By using GitHub as your database, you're not only taking advantage of a free platform but also minimizing your carbon footprint.

### Climate-Aware Distribution

Our REST API is spread across multiple geographies that have a low carbon footprint. This means that your data storage is distributed in a way that is as green as possible. It's a bit like choosing to use renewable energy for your home - you're still getting the power you need, but in a way that is much kinder to the planet.

### JSON Support

In its current Alpha stage, ClimateWarrior supports JSON, a lightweight data-interchange format that is easy for humans to read and write and easy for machines to parse and generate. This means that you can store your data in a format that is universally understood and widely used. As we continue to develop and improve ClimateWarrior, we plan to extend our support to other media types, including images, videos, PDFs, and more.

### Automatic Versioning

One of the key features of ClimateWarrior is the use of Git's powerful version control feature. This allows you to keep track of the changes made to your data over time. By maintaining a historical record of your data, you can revert back to a previous version if needed, compare changes over time, and have a clear audit trail of data modifications.

### Edge Proxies

ClimateWarrior uses edge proxies to handle your API requests. These proxies are located near you, which reduces latency and improves performance. Plus, they delegate compute to the data center within the geography with the lowest electricity grid carbon intensity, making the process more energy-efficient.

### Software Carbon Intensity (SCI) Tracking

ClimateWarrior helps you monitor your carbon footprint with each API request. The amount of carbon produced by every request is logged in AWS Opensearch and can be queried or viewed on a user-friendly dashboard. By tracking your Software Carbon Intensity (SCI), you can gain valuable insights into the environmental impact of your software and look for ways to reduce it.

### Carbon Metrics Export

ClimateWarrior allows you to export and publish your logged carbon metrics. This feature gives you the opportunity to share your green initiatives with stakeholders, investors, customers, and the wider community. It also serves as a valuable marketing tool, demonstrating your commitment to sustainability and eco-friendly practices.

## Installation
 
To get started with ClimateWarrior, follow these easy steps:

1. Install the GitHub app to your repository.
1. Once installed, you'll receive an API key. Use this API key to interact with the REST API.

## Usage
 
Access your data using the REST API. For instance, to create a new JSON file:

```
POST /repos/:owner/:repo/contents/:path
{  
"message": "my new file",  
"content": "base64_encoded_content",  
"branch": "name_of_your_branch"  
}  
```

For more examples and detailed API documentation, please refer to our [API Docs](https://oai.azure.com/portal/15de48fc89c64b0eaed5282bdfe2c9a8/URL).

## How it works
 
ClimateWarrior transforms your GitHub repository into a green, climate-aware database. The REST API enables you to perform CRUD operations directly onto your repository, with all changes tracked by Git's versioning system. Each request is handled by an edge proxy near you, which delegates compute to the data center with the lowest electricity grid carbon intensity—significantly reducing your software's carbon footprint.

## Security
 
Your data's security is our topmost priority. Our API uses secure HTTPS connections and requires JSON Web Tokens (JWT) for all requests. This ensures that your data is always protected. Besides, by using GitHub, you can leverage their in-built security features.

## Contribute
 
We welcome contributions! If you want to enhance ClimateWarrior, feel free to submit a pull request.
License
 
ClimateWarrior is available under the MIT License.

## Contact
 
For queries, suggestions, or just to say hello, please reach us at [hello@climatewarrior.com](mailto:hello@climatewarrior.com)