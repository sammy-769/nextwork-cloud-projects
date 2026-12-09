<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Website Delivery with CloudFront

**Project Link:** [View Project](https://nextwork.ai/projects/c1513937-a6bf-53e9-9512-a7d466c0e79c)

**Author:** Sammy Shah Saleh

---

![](https://nextwork.ai/sammy769/uploads/c1513937-a6bf-53e9-9512-a7d466c0e79c_1dddddwe)

## Introducing Today's Project!

Today, I set up a static website hosting solution using Amazon S3 and Amazon CloudFront. I created an S3 bucket to store my website files, configured CloudFront to distribute the content globally, and managed access permissions for both services. I also compared different website hosting methods and analysed their performance.

### ✍️ What are we doing in this step?

In this step, I created a new Amazon S3 bucket to store the files for my static website.

### Tools and concepts

I learnt how to use Amazon S3 to store static website files and Amazon CloudFront to distribute them globally. I also learnt about CloudFront distributions, origins, edge locations, caching, Origin Access Control (OAC), S3 bucket policies and permissions. Additionally, I compared the website loading performance of S3 and CloudFront.

### Project reflection

I took approximately 1.5 hours to complete this project.

I wanted to gain practical experience in hosting and delivering static websites using AWS. I was particularly interested in understanding how CloudFront improves website performance and how to securely connect it to a private S3 bucket without allowing public access.

## Set Up S3 and Website Files

I used an S3 bucket to store my static website files, such as HTML, CSS, JavaScript and images, so they could be served to visitors through Amazon CloudFront.

### ✍️ What are we doing in this step?

In this step, I uploaded my website files to the S3 bucket so that Amazon CloudFront could retrieve and distribute them to visitors.

I downloaded three website files:

1. `index.html` – contained the website's structure and content.
2. `style.css` – controlled the website's appearance and styling.
3. `script.js` – handled the website's interactive functionality using JavaScript.

I opened the `index.html` file in my Vivaldi browser to check that the website loaded correctly and that its content and styling were displayed as expected.

![Set Up S3 and Website Files](https://nextwork.ai/sammy769/uploads/c1513937-a6bf-53e9-9512-a7d466c0e79c_qgo7wcd3)

### ✍️ What are we doing in this step?

In this step, I configured an Amazon CloudFront distribution to deliver my static website content globally, improving loading performance for visitors by serving content from edge locations closer to them.

## Exploring Amazon CloudFront

Amazon CloudFront is a **Content Delivery Network (CDN)** provided by AWS. It delivers content, such as HTML pages, images, CSS and JavaScript files, to users through a global network of edge locations.

Instead of every visitor retrieving files directly from the origin server, CloudFront caches content at edge locations closer to users. This reduces latency and improves website loading speed.

**In simple terms:** S3 stores my website files, while CloudFront helps deliver those files quickly to visitors around the world.

In Amazon CloudFront, a **distribution** is the configuration that tells CloudFront how to deliver your content to users.

It defines things such as:
- **Origin:** Where the original content is stored, such as an S3 bucket.
- **Cache behaviour:** How CloudFront caches and handles requests.
- **Access permissions:** Who can access the content and how CloudFront accesses the origin.
- **Domain name:** The CloudFront URL visitors use to access your website.

I created a CloudFront distribution and selected my S3 bucket as the origin. I configured the distribution to deliver my website files through CloudFront's global network of edge locations.

### ✍️ What are we doing in this step?

In this step, I accessed my website using the CloudFront distribution's domain name to verify that it was successfully delivering my website content.

### ✍️ Why do you think you ran into an access denied error?

I encountered an Access Denied error because Amazon S3 blocks public access by default. My S3 bucket did not allow public access to its objects, so CloudFront could not retrieve the website files using the existing configuration.

![Exploring Amazon CloudFront](https://nextwork.ai/sammy769/uploads/c1513937-a6bf-53e9-9512-a7d466c0e79c_qgo7wcdt)

## Handling Access Issues

I encountered an Access Denied error because Amazon S3 blocks public access by default. My S3 bucket did not allow public access to its objects, so CloudFront could not retrieve the website files using the existing configuration.

### ✍️ What are we doing in this step?

In this step, I updated my CloudFront origin settings to configure how CloudFront accessed my S3 bucket, allowing it to retrieve my website files securely.

My distribution had three origin access options:

1. **Public:** The S3 bucket had to allow public access.
2. **Origin Access Control (OAC):** The S3 bucket could restrict access to CloudFront only.
3. **Legacy Access Identities (OAI):** Used the older CloudFront Origin Access Identity method to access the S3 bucket.

I selected the second option, **Origin Access Control (OAC)**, which was the recommended option. This allowed me to keep my S3 bucket private while granting CloudFront permission to retrieve and deliver my website files.

Origin Access Control (OAC) is an Amazon CloudFront feature that allows CloudFront to securely access content stored in an origin, such as a private S3 bucket.

It uses AWS permissions to ensure that only authorised CloudFront distributions can access the bucket. This allows me to keep my S3 bucket private without making its contents publicly accessible.

![Handling Access Issues](https://nextwork.ai/sammy769/uploads/c1513937-a6bf-53e9-9512-a7d466c0e79c_egrhntyu)

## Updating S3 Permissions

A bucket policy update was still needed because selecting Origin Access Control did not automatically grant CloudFront permission to access my S3 bucket. I needed to update the bucket policy to explicitly allow my CloudFront distribution to retrieve objects using the `s3:GetObject` permission while keeping the bucket private.

### ✍️ What are we doing in this step?

In this step, I updated my S3 bucket policy to grant my CloudFront distribution permission to access and retrieve website files while keeping the bucket private.

This bucket policy allowed my CloudFront distribution to retrieve objects from my S3 bucket using the `s3:GetObject` permission. It restricted access to a specific CloudFront distribution through the `AWS:SourceArn` condition. This allowed me to keep my S3 bucket private while still delivering my website content through CloudFront.

![Updating S3 Permissions](https://nextwork.ai/sammy769/uploads/c1513937-a6bf-53e9-9512-a7d466c0e79c_eg98ntyu)

## S3 vs CloudFront Load Times

CloudFront loaded my website faster (100–180 ms) compared with S3 (400–500 ms) because CloudFront uses a global network of edge locations to cache and deliver content closer to visitors. With S3, requests were served directly from the bucket's AWS Region, which could be farther away. This increased latency compared with CloudFront.

I would choose **S3 static website hosting** for simple websites with relatively low traffic, where global performance and advanced content delivery features are not major requirements.

I would choose **CloudFront** for websites serving users across different geographical locations, where low latency, faster loading times, caching and improved security are important.

Overall, CloudFront would be my preferred choice for production websites because it provides better global content delivery and can keep the S3 bucket private using Origin Access Control (OAC).

![S3 vs CloudFront Load Times](https://nextwork.ai/sammy769/uploads/c1513937-a6bf-53e9-9512-a7d466c0e79c_12verpuh)
