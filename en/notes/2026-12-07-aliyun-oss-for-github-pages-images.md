> [中文](../../notes/2026-12-07-用阿里云OSS加速GitHub-Pages上的图片.md) · English

# Speed up GitHub Pages images with Alibaba Cloud OSS

Leave the page on GitHub Pages. Copy only the images to a public-read bucket in China East 1 (Hangzhou), so visitors in China load images from Alibaba Cloud instead of asking `github.io` for them.

The page's HTML and scripts still load from GitHub Pages. This note only shortens the image hop. Compress the images first, convert them to WebP, and use English or pinyin filenames. See [Zhijiu: three things to do to images before a page goes live](2026-12-07-zhijiu-three-things-before-images-go-live.md).

Give the image host its own bucket, and set that bucket to public read. A bucket that holds unpublished work stays private. Do not use it as an image host. Keep the copy key on your own computer. Do not write it into the page, and do not commit it to GitHub.

## 1. Create a public-read bucket in Hangzhou

In the Alibaba Cloud console, open Object Storage Service (OSS) and create a bucket:

- Region: China East 1 (Hangzhou). The region id in the public URL is `oss-cn-hangzhou`.
- Read/write permission: **public read**. Do not choose public read/write. That lets anyone upload into the bucket.
- A new bucket often turns on Block Public Access by default. While that is on, public read does nothing, and images in the page return 403. Turn it off for this image-host bucket.

Do not turn on hotlink protection yet. If the allowed referer does not include the GitHub Pages address, every image is a 403.

## 2. Set up the copy on your own computer

Create a RAM user that exists only for this bucket, turn on programmatic access, and get an AccessKey. Grant only list, upload, read, and delete on this bucket. Put that key pair in the rclone config on this machine, not in the project folder.

Install [rclone](https://rclone.org/downloads/), run `rclone config`, create a remote, choose type `s3` and provider `Alibaba`. The config block looks like this. Use your own key, and the bucket name from the previous step:

```ini
[aliyun-images]
type = s3
provider = Alibaba
access_key_id = your AccessKey ID
secret_access_key = your AccessKey Secret
endpoint = https://oss-cn-hangzhou.aliyuncs.com
acl = public-read
```

`acl = public-read` lets each copied file be read without signing in. If you omit that line, the bucket can be public-read and the file can still 403.

## 3. Copy the images

Run this from the project directory. Replace `public/images` with the folder that holds your images:

```bash
rclone copy public/images aliyun-images:your-bucket-name/images --progress
```

`copy` adds and overwrites files with the same name. It does not delete old files that are no longer in the source. After the page is using the new images, use `rclone sync` if you want the bucket to match the folder exactly. `sync` deletes files in the destination that the source folder no longer has.

When the copy finishes, the OSS console should show objects such as `images/huixique.webp`. The filenames match the repository.

## 4. Point the page at OSS

Keep the filename. Change only the host. Do not put a GitHub Pages project prefix (for example `/zhijiu/`) into the OSS URL.

```text
https://your-bucket-name.oss-cn-hangzhou.aliyuncs.com/images/huixique.webp
```

A data file can keep one shared prefix, with filenames still like `huixique.webp`. Commit and push after the change. GitHub Pages updates the page. You do not push the images again.

The images can stay in the repository as the source files. The page should stop referencing a Pages path such as `/images/...`.

## 5. Confirm that visitors in China are loading from Alibaba Cloud

Open the live page, and in the developer tools filter Network for images. The address should be on `your-bucket-name.oss-cn-hangzhou.aliyuncs.com`, not `github.io`.

| What you see | Check first |
| --- | --- |
| 403 | Is Block Public Access still on? Is the file public-read? Is hotlink protection blocking the Pages domain? |
| 404 | Do the filename and path match, including case? Was a Chinese filename renamed? |
| Opening the image in the address bar downloads it | See the next paragraph. An `<img>` in the page can still display it |

If you paste the default domain into the address bar, a bucket created after 24 September 2019 makes the browser download the image instead of previewing it. Alibaba Cloud adds `Content-Disposition: attachment` on the default domain. The same URL inside an `<img>` usually still displays.

If images in the page also download or fail to show, bind your own domain to the bucket and use that domain in the page. A bucket in mainland China requires the bound domain to have finished ICP filing. Without filing, keep the default domain above. Alibaba Cloud's own guide: [Access buckets via custom domain names](https://help.aliyun.com/zh/oss/user-guide/access-buckets-via-custom-domain-names).

An `<img>` does not need cross-origin configuration. You need CORS only when a script reads the image bytes (drawing to a canvas, then processing). Add one rule for the GitHub Pages domain the page is served from, and allow `GET`.

## 6. Replacing an image later

After you replace the file locally, run the `rclone copy` from step 3 again. A file with the same name is overwritten. Refresh the live page. If you need to, add a query string to the URL so the browser does not keep the old file.

Read the bill in the OSS console. For an image host like this, the cost is mostly outbound traffic when other people download the images. Storage is only the compressed copy.

