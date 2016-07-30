```Swift
//
//  BannerView.swift
//  BannerViewDemo
//
//  Created by 程庆春 on 16/7/23.
//  Copyright © 2016年 qiuncheng.com. All rights reserved.
//

import UIKit

class BannerView: UIView, UIScrollViewDelegate {

    // MARK: - public
    var imageNames: [String]! {
        didSet {
            self.pageControl.numberOfPages = imageNames.count
//            self.setupSubviews()
            self.setupScrollView()
        }
    }

    // MARK: - Lazy
    lazy var scrollView: UIScrollView = {
        let scrollView = UIScrollView()

        scrollView.alwaysBounceVertical = false
        scrollView.bounces = true
        scrollView.pagingEnabled = true
        scrollView.scrollEnabled = true
        scrollView.showsVerticalScrollIndicator = false
        scrollView.showsHorizontalScrollIndicator = false

        return scrollView
    }()
    lazy var pageControl: UIPageControl = {
        let pageControl = UIPageControl()
        pageControl.currentPageIndicatorTintColor = UIColor.redColor()
        pageControl.pageIndicatorTintColor = UIColor.whiteColor()
        return pageControl
    }()

    // MARK: - Init
    override init(frame: CGRect) {
        super.init(frame: frame)
//        self.setupSubviews()
        self.setupScrollView()
    }

    required init?(coder aDecoder: NSCoder) {
        super.init(coder: aDecoder)
//        self.setupSubviews()
        self.setupScrollView()
    }
    // MARK: - setup

    func setupSubviews() {
        self.addSubview(scrollView)
        self.addSubview(pageControl)

        scrollView.translatesAutoresizingMaskIntoConstraints = false
        pageControl.translatesAutoresizingMaskIntoConstraints = false

        self.addConstraints(NSLayoutConstraint.constraintsWithVisualFormat("V:|[v]|", options: [], metrics: nil, views: ["v": scrollView]))
        self.addConstraints(NSLayoutConstraint.constraintsWithVisualFormat("H:|[v]|", options: [], metrics: nil, views: ["v": scrollView]))

        self.addConstraints(NSLayoutConstraint.constraintsWithVisualFormat("V:[p(==20)]-10-|", options: [], metrics: nil, views: ["p": pageControl]))
        self.addConstraints(NSLayoutConstraint.constraintsWithVisualFormat("H:[p(==100)]-10-|", options: [], metrics: nil, views: ["p": pageControl]))

        /**
         初始化scrollView
         */
//        self.setupScrollView()
    }

    func setupScrollView() {
        scrollView.delegate = self

        for index in 0 ... imageNames.count+1 {
            let imageView = UIImageView(frame: CGRect(x: self.width*CGFloat(index), y: 0, width: self.width, height: self.height))
            var picName = String()
            switch index {
            case 0:
                picName = imageNames[imageNames.count-1]
                break
            case imageNames.count + 1:
                picName = imageNames[0]
                break
            default:
                picName = imageNames[index-1]
                break
            }

//            imageView.af_setImageWithURL(NSURL(string: picName)!)
            imageView.image = UIImage(named: picName)
            imageView.contentMode = .ScaleToFill
            imageView.clipsToBounds = true
            imageView.userInteractionEnabled = true
            scrollView.addSubview(imageView)
        }
        scrollView.contentSize = CGSize(width: self.width * CGFloat(imageNames.count + 2), height: self.height)
        scrollView.contentOffset = CGPoint(x: self.width, y: 0)

        self.startTimer()
    }

    // MARK: - Timer 
    var timer: NSTimer?
    var i = 1
    private func startTimer() {
        if timer != nil {
            self.stopTimer()
        }
        timer = NSTimer.scheduledTimerWithTimeInterval(2, target: self, selector: #selector(autoScroll), userInfo: nil, repeats: true)
        NSRunLoop.currentRunLoop().addTimer(timer!, forMode: NSDefaultRunLoopMode)
    }
    private func stopTimer() {
        timer?.invalidate()
        timer = nil
    }
    func autoScroll() {
        if i == imageNames.count + 1 {
            i = 1
        }
        i += 1
        scrollView.setContentOffset(CGPoint(x: self.width * CGFloat(i), y: 0), animated: true)
    }

    func scrollViewDidScroll(scrollView: UIScrollView) {
        if scrollView == self.scrollView {
            let contentOffsetX = scrollView.contentOffset.x

            if contentOffsetX == 0 {
                scrollView.contentOffset = CGPoint(x: self.width * CGFloat(self.imageNames.count), y: 0)
            }
            if contentOffsetX == CGFloat(self.imageNames.count + 1)*self.width {
                scrollView.contentOffset = CGPoint(x: self.width, y: 0)
            }
            let index = scrollView.contentOffset.x / self.width - 0.5
            self.pageControl.currentPage = Int(index)
        }
    }
    func scrollViewDidEndDragging(scrollView: UIScrollView, willDecelerate decelerate: Bool) {
        self.stopTimer()
    }
    func scrollViewWillBeginDragging(scrollView: UIScrollView) {
        self.startTimer()
    }
    
}

```